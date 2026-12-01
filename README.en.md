# Domador

Domador is a native Windows control panel for a Lenovo Legion laptop: thermal modes, fan behaviour, CPU power limits, temperature and fan telemetry, and per-process tuning in one window. The goal is to replace **Lenovo Vantage**, **Legion Arena**, **Lenovo Legion Toolkit**, **Legion Fan Control**, **UXTU** and **Ryzen Controller** with one app, and to cover the process-priority work I used **Process Lasso** for.

It is written in Rust, with an egui/eframe UI and three binaries. There is no WebView in the main path, no Windows service (an optional scheduled task is available for elevation), no account and no telemetry.

## Screenshots

![Domador processes view](docs/screenshot.png)

<!-- TODO: José, capture the Legion tab as docs/screenshot-legion.png and uncomment this line.
     docs/ has older Legion experiments (legion-simplified.png, legion-admin.png); using one of
     those would show a build the rest of this README no longer describes.
![Domador Legion view](docs/screenshot-legion.png)
-->

<!--
Screenshots to take before publishing:

1. docs/screenshot.png: Processes tab, default window size, dark theme. Show the process table with CPU and private memory columns, one row selected, and the detail card open on the right.
2. docs/screenshot-legion.png: Legion tab. Show thermal mode, both fan RPMs, CPU/GPU temperatures, the CPU long/short power limits, and the 10-point fan table in one frame.
3. docs/screenshot-telemetry.png: Telemetry section with a 60-minute CPU/GPU temperature chart and the fan curve summary visible.

Use 100% scaling and a neutral desktop background. Do not show a machine name, user name or serial number.
-->

## The problem

A Legion laptop out of the box needs too many programs to answer one question: who is allowed to touch the embedded controller right now?

- **Vantage and Legion Arena** install services and an update stack, expose the official thermal modes, and do not give me a real fan table.
- **Lenovo Legion Toolkit** is a good all-rounder, but it is a .NET application and, on the Gen 6 machine I have, it does not add a fan curve.
- **Legion Fan Control** does own the fan curve on Gen 6, but it is a separate app with its own admin requirement and its own idea of the current thermal mode.
- **UXTU** and **Ryzen Controller** overlap: both set CPU power limits, neither can undervolt the 5800H, and running both is a way to get inconsistent values.
- **MSI Afterburner** is still the right tool for GPU voltage and clocks, so it stays.

Two programs writing the same EC produce the classic failure: the thermal mode flaps, a fan table is rejected, or one app silently overwrites the other. Windows Task Manager does not help with the process side either. It shows working set instead of private commit, has no persistent rules, no per-process EcoQoS control and no local API.

I wanted one process that owns one config, states plainly which parts of the hardware it can control, and exposes the same operations to a human and to an agent.

## How it works

Domador ships three binaries:

| Binary | Role |
|---|---|
| `domador.exe` | Engine, CLI, local HTTP API and MCP server |
| `domador-ui.exe` | Native egui/eframe window |
| `domador-tray.exe` | Animated tray icon and menu |

The UI and the tray are clients. Closing the UI does not stop the engine.

### Process side

`src/engine.rs` runs the tick loop. Each tick asks `src/sys.rs` for a snapshot; the process list comes from a single `NtQuerySystemInformation(SystemProcessInformation)` call in `src/nt.rs`, with a reused buffer and a struct layout checked at compile time with `offset_of!`. `sysinfo` is used only for global CPU and RAM. That replaced a per-process walk that opened hundreds of handles every tick.

`src/win.rs` holds the bulk of the Win32 process wrappers: priority classes, affinity masks, EcoQoS through `SetProcessInformation`, I/O and memory priority, `EmptyWorkingSet`, window enumeration, power plans and admin detection. The sensor modules (`src/nt.rs`, `src/cputemp.rs`, `src/ec.rs`, `src/pawnio.rs`) contain small unsafe blocks around the NT call and PawnIO; everything else works through safe abstractions, and every handle is closed by a guard.

On top of that:

- **ProBalance** is opt-in and off by default. It watches per-process CPU against a threshold and a sustain time, lowers priority instead of killing, restores when the process falls below a second threshold, and then waits out a cooldown. A fast path handles a process taking 25% of the machine for 2 seconds; the slow path handles sustained moderate load. Foreground and interactive processes can be skipped, and a manual protect list always wins.
- **Rules** match by full path, executable name or wildcard and set priority, affinity, EcoQoS, I/O priority, memory priority, `keep_alive` and `max_instances`. They persist in the local JSON config and are applied when a process starts.
- **The runaway watchdog** flags a process with no window that stays above a CPU threshold for N minutes. It defaults to warn at 6% for 5 minutes and can be set to kill.
- **SmartTrim** is opt-in: it trims working sets above a RAM threshold, skipping small processes. `trim-idle` only touches background processes with low CPU; `trim-all` is the blunt version.
- **MemGuard** watches commit against the commit limit and available RAM, marks warn and critical levels with a cooldown, and can relieve background working sets. It never kills a process and never touches the foreground window.

### Legion side

`src/legion.rs` talks to the Lenovo WMI classes in `root\WMI` directly, without PowerShell. One worker thread named `legion-wmi` owns the COM connection and serializes every read and write. COM objects are not `Send`, and the EC tolerates two owners badly, so both problems are solved by having a single owner. The worker caches status for 2 seconds and reconnects on demand.

It uses `LENOVO_GAMEZONE_DATA` for thermal mode, fan speeds and temperatures; `LENOVO_FAN_METHOD` for the full-speed switch and the fan table; `LENOVO_CPU_METHOD` for long and short CPU power limits; and `LENOVO_LIGHTING_METHOD` to read the power-button LED state. Reads use the instance path the Lenovo provider expects, and methods without input parameters are handled separately because `GetMethod` returns null for them.

Every write follows the same rules:

1. It requires admin. Without elevation the API returns a clear 403 instead of a generic failure.
2. It saves the previous value to `legion.json` before writing. The first saved value is the factory value and is not overwritten by later changes.
3. It re-reads the value when it can and reports whether the firmware confirmed it.
4. The fan table is only written if a real stock table could be read first. If there is no backup, the write is refused; the app does not invent a table.

The fan table is 10 integers in the firmware's 1-10 levels, packed into the 64-byte `FanTable` structure (`FSTM`, `FSID`, `FSTL`, then ten little-endian `u16` values). These are levels, not RPM and not percentages. CPU power limits are validated against the `min`, `max` and `step` the firmware reports, and out-of-range values are rejected with the exact range.

### Sensors and telemetry

The BIOS on this machine returns 0 for `GetCPUTemp`, so `src/cputemp.rs` reads the CPU's Tctl register through **PawnIO** and its signed `AMDFamily17` module: SMN register `0x00059800`, read-only. If PawnIO is not installed or the CPU is not AMD Zen, the reading is `None` and the UI explains how to enable it.

`src/ec.rs` reads the public ACPI EC window through PawnIO's `LpcACPIEC` module using the standard read command on ports `0x66`/`0x62`. It never writes a register, never changes bank, and takes the `Global\Access_EC` mutex so it does not collide with Windows or another monitoring tool.

`src/telemetry.rs` samples every 2 seconds on its own thread: EC temperatures and fan RPMs through the Legion worker, GPU temperature, power and clocks through `nvidia-smi` every 5 seconds. It keeps a 24-hour ring buffer in memory and appends to `%LOCALAPPDATA%\Domador\telemetry.csv`, with rotation at 8 MiB and two old files kept. A missing reading is stored as `null`, never as zero.

`src/adaptive.rs` evaluates the same samples every 2 seconds. Its ladder is short on purpose: sustained heat turns full speed on; critical heat plus `fans_cpu` lowers the long CPU limit one firmware step. It restores CPU first and fans second, with hysteresis, dwell and cooldown. It never changes the thermal mode, and without admin or WMI it does nothing.

### API, MCP and UI

`src/api.rs` is a local HTTP server on `127.0.0.1` using `tiny_http`. It validates the `Host` header against loopback, requires `X-Domador: 1` on POST, caps the body at 64 KiB and limits concurrent requests. That is CSRF protection, not authentication: any local process can call it.

`src/mcp.rs` exposes the same operations over MCP on stdio, as a proxy to the running API. It needs `domador serve` on the same port. The tool list covers status, processes, priority, affinity, EcoQoS, profiles, rules, restore, power plans, memory, trim and families.

`src/bin/ui.rs` has four tabs: Processes, Health, Settings and Legion. Health shows commit versus limit, kernel pool, cache and processes ranked by private memory, plus the GPU card and runaway list. Legion shows thermal mode, fan RPM, temperatures, CPU limits, the 10-point fan table, telemetry and the adaptive loop.

## Alternatives I considered

- **Process Lasso.** It solves part of the process problem, but it is closed source, installs a service and has no local API or MCP surface. I wanted the engine to be inspectable and scriptable.
- **Vantage and Legion Arena.** They are the official path, but they bring services, an update stack and no real fan table. They also compete for the EC with anything else that writes it.
- **Lenovo Legion Toolkit.** A strong project and the closest single replacement, but it is .NET and does not add a fan curve on Gen 6. It also does not cover per-process rules or a local API.
- **Legion Fan Control as the fan layer.** On Gen 6 the BIOS does not let me write the fan curve over WMI, and LFC owns that curve through the EC. So I stopped treating it as an enemy: Modo Jefe (Boss Mode) now leaves `LegionFanControl` alone instead of killing it and leaving the EC without a curve.
- **UXTU and Ryzen Controller.** They set power limits, which Domador also does, but the 5800H does not allow per-core undervolt in the mobile H series. Keeping both installed only creates two owners for the same limits.
- **MSI Afterburner for GPU tuning.** Domador reads GPU telemetry and can set the Windows GPU preference per executable, but it does not replace Afterburner's voltage curve. That remains a deliberate boundary.
- **WinRing0 for sensor access.** I did not want to ship or depend on a general-purpose kernel driver. PawnIO with signed modules gives read-only access to the same registers without Domador carrying its own driver.

## Known limitations

- **One machine is verified.** Development and testing happened on a Legion 5 Pro 16ACH6H (82JQ) with BIOS GKCN65WW. Other Legion models expose different WMI classes and different firmware limits. Detection is defensive, but I cannot claim support for hardware I have not run.
- **Admin is required for the Legion panel.** Without elevation, Windows blocks EC reads and writes. The UI shows a limited state instead of inventing values.
- **Gen 6 fan control is partial.** On this BIOS, `Fan_Set_FullSpeed` can be ignored and the fan table is not writable over WMI. The app detects the ignored write and says so, but it cannot force the fans. Legion Fan Control remains the owner of the curve on this generation, which is why Modo Jefe protects it.
- **The "fan curve" is a 10-level firmware table, not temperature-to-RPM.** There is no per-temperature editor and no independent RPM target. The levels are whatever the firmware means by 1-10.
- **The write path is guarded but not proven on a second unit.** Every write is re-read when the firmware allows it, and the 64-byte format has unit tests, but I have not validated fan and CPU-limit writes across multiple BIOS revisions. <!-- TODO: confirm -->
- **No battery charge limit, no hybrid/dGPU/MUX switch, no keyboard RGB and no BIOS settings.** These are common Legion features and they are not implemented.
- **No CPU undervolt.** The 5800H does not expose per-core Curve Optimizer in this platform, so Domador only moves power limits. GPU undervolt and overclock stay in Afterburner.
- **The adaptive loop never changes thermal mode.** It only uses full speed and the long CPU limit. If the firmware ignores full speed in Quiet mode, the log records the failure and there is no fallback tactic.
- **No watchdog after a crash.** If Domador dies after writing a fan table or thermal mode, nothing restores the stock values automatically. The backup stays on disk for a manual `/api/legion/restore`.
- **One EC owner.** Vantage, LLT or LFC can overwrite the mode or table while Domador is running. Modo Jefe reports and closes some competitors, but it does not enforce exclusive ownership.
- **The API has no authentication.** It is loopback-only with a CSRF header. Do not expose it to the network.
- **No installer artifact and no code signing.** The Inno Setup source exists, but there is no compiled or signed release; SmartScreen will warn.
- **The benchmark is old and narrow.** It was measured on one machine, on an older engine build, and the native UI was not included. There are no FPS numbers. I do not quote those results as current. <!-- TODO: medir -->
- **Platform scope.** Windows 10/11 x64 only. GPU telemetry requires NVIDIA and `nvidia-smi`; CPU temperature requires an AMD Zen CPU and PawnIO; the UI needs a working OpenGL renderer.
- **Legion history starts on the first Legion request.** The sampler is not started by the engine alone, so the first part of a session has no history until the tab or API is opened.

## Build and run

Requirements: Windows 10 or 11 x64, Rust 1.88 or newer (`rust-version` in `Cargo.toml`), and the MSVC build tools.

```bash
cargo build --release --bins
```

That produces `target\release\domador.exe`, `domador-ui.exe` and `domador-tray.exe`. Keep the three in the same folder; the UI and tray look for the engine next to them.

```bash
domador                     # engine plus the native UI
domador --no-open           # engine and API, no UI
domador serve               # engine and JSON API only
domador serve --port 9000
domador status              # profile, power plan and top processes
domador profile gaming juego.exe
domador power list
domador set --pid 4321 --priority high --affinity 0-3,8 --eco on
domador stop                # stop the engine and restore the power plan
```

For Legion control, start the engine elevated, or use **Reiniciar como administrador** (Restart as administrator) in the tray. `scripts/install-admin.ps1` creates a scheduled task with `RunLevel Highest`; it is idempotent and does not start the task unless `-Start` is passed.

Tests:

```bash
cargo test --all-targets
```

The suite covers process controls, persistent rules, API host/header/body limits, MCP handshake, the NT snapshot, `powercfg`, the `/api/state` contract, family grouping, MemGuard limits and trim. One Legion WMI diagnostic is ignored because it needs specific hardware.

The installer source is in `installer/` and builds with Inno Setup 6.3+:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File installer\build.ps1
```

There is no published artifact yet.

## What I would do next

These are planned, not done.

1. **Build a per-model verification matrix.** For each Legion generation and BIOS, record whether thermal mode, full speed, the fan table and CPU limits are readable and writable. The UI already hides some unsupported controls; the matrix should make that consistent and testable instead of leaving it to per-model guesses. <!-- TODO: confirm -->
2. **Add a restore watchdog.** If the engine exits unexpectedly, a small helper should restore the last known stock thermal mode, fan table and CPU limits from `legion.json`.
3. **Investigate battery charge limiting and hybrid/dGPU switching.** Both depend on WMI methods that may not exist on this model. I will only add them after confirming the calls on hardware, not by guessing. <!-- TODO: confirm -->
4. **Re-run the benchmark on the current build and publish only with the result file.** Same machine, same load, engine and UI measured separately, plus a CapFrameX run for the gaming profile. Until then the README should not quote performance numbers. <!-- TODO: medir -->
5. **Sign and publish the installer**, and test it on a clean Windows VM.
6. **Finish the smaller process-side gaps**: CPU sets, a startup/groups view, and a longer history view in the UI.

## License

MIT.
