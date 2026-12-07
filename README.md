# Pulse-Utility-UI

A single-file native Win32 C++ utility and companion expression compiler for Windows (`D:\Pulse`), featuring live system telemetry, a self-maintenance runtime engine, process snapshots, clipboard vault logging, and hardware/driver inspection.

## Features

* **Win32 GUI & Loop Control:** Toggleable continuous tick loop (`Start Loop` / `Stop Loop`, `Auto Loop`, or `--loop` flag), single-step execution (`Run Once`), file healing (`Heal Files`), live status bar, and scrolling event log.
* **System Telemetry & Process Watcher:** Samples physical memory load, available/total RAM, system uptime, and active processes via Toolhelp snapshots.
* **Self-Maintenance & Tier Progression:** Automatically checks and initializes `pulse_config.ini`, `pulse_vault.log`, and `pulse_state.dat`, tracking ticks, heals, and tier upgrades (up to Tier 5).
* **Clipboard Vault:** Captures new text clipboard entries (up to 2,048 characters) with timestamps into `pulse_vault.log`.
* **Driver Inspector:** Enumerates present devices via SetupAPI (`SetupDiGetClassDevsW`), flags devices needing attention (`CONFIGFLAG_REINSTALL` / `CONFIGFLAG_FAILEDINSTALL`), and writes full reports to `pulse_drivers.txt`.
* **Companion Compiler (`pulse_cc.cpp`):** Lexes and compiles expressions (`let`, `print`, `return`, `+`, `-`, `*`, `/`) into x86-64 assembly (`out.s`) and builds `pulse.exe` using `g++`.

## Build & Run

### Build `Pulse.cpp` (`pulse.exe`)

```powershell
g++ -std=c++17 -O2 -mwindows Pulse.cpp -lpsapi -lshell32 -lsetupapi -luser32 -lgdi32 -o pulse.exe
