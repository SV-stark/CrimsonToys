# Changelog

All notable changes to **CrimsonToys** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.0.2] - 2027-01-01

### Added
- **Built-in tweak presets**: one-click **Privacy**, **Gaming**, and **Minimal** bundles on the Profiles page.
- **One-click elevation**: **Relaunch as Admin** button directly inside the standard-user alert banners on Home and Health (via `GetModuleFileNameW` + `ShellExecuteW` `runas`).
- **Search bars**: live case-insensitive search added to both **Services** and **Tweaks**.
- **Unit tests**: added `core_tests.blood` with 10 tests covering `compute_health`, `cpu_percent`, `size_text`, `contains_ci`, `app_group`, `ttt_win`, `tweaks.key` uniqueness, profile resolution, and presets.

### Changed
- **Stable tweak profiles**: TSV export/import now keys tweaks by `HKCU|path|value` / `HKLM|path|value` instead of fragile numeric indices, with backward-compatible fallback for older index-based profiles.
- **Faster startup & lazy loading**: Apps, Services, Boost, and Tweaks/Profiles now load on first visit (or immediately when opened via CLI page arg).
- **Live Home tick on launch**: switched `main.blood` to `ui.app.Runner` with `Shell.every(1s, .Tick)` so live telemetry starts automatically on Home and pauses off Home.
- **Lighter polling**: split `SysInfo` into `collect_static_info` and `refresh_live_info` so the 1-second tick only refreshes RAM, disk, uptime, battery, and health score.
- **Batched disk cleaner scan**: `clean_sizes_all` measures all 6 cleaner targets in a single `powershell.exe` call instead of 4 sequential spawns.
- **Registry buffer sizing**: reduced `raw_read` initial allocation from 8 KB to 512 bytes (still grows dynamically on `ERROR_MORE_DATA`).
- **Deduplication & cleanup**: consolidated `toggle_startup`/`set_startup`, `uninstall_app`/`launch_uninstall`, and tweak read/write helpers; removed hardcoded probe in `cli.blood`'s `debug` mode.

### Fixed
- Fixed 64-bit `REG_QWORD` truncation in `win.enum_values`.
- Added `ExpandEnvironmentStringsW` so `REG_EXPAND_SZ` registry strings expand properly in `reg_read_str` and `enum_values`.
- Guarded `plat.cpu_percent` against non-monotonic counter underflow and clamped to `100%`.
- Hardened `plat.launch_uninstall` quoting for uninstaller paths containing spaces.

## [0.0.1] - 2027-01-01

### Added
- Initial release of **CrimsonToys**, a native Windows 10/11 control center written in Blood (`0.0.30`) with PoraUI (`v0.4.0`) and direct Win32 FFI.
- **Home**: live system telemetry (OS, CPU, GPU, RAM, disk, uptime, battery, pending reboot), Health Score (0–100), and quick actions.
- **Apps**: installed application listing with alphabetical filters, pagination, and vendor uninstaller launch.
- **Services**: Windows service listing via CIM with filtering and `sc.exe` start/stop/restart/startup-mode controls.
- **Boost**: power plan management (including adding Ultimate Performance) and reversible startup item toggling via `HKCU\Software\CrimsonToys\DisabledRun`.
- **Health**: health score breakdown, 6-target disk cleaner, and elevated SFC / DISM / DNS flush actions.
- **Tweaks**: 59 curated registry tweaks across 8 categories with live read-back state.
- **Games**: built-in Tic-Tac-Toe, Guess the Number, and Reaction Test mini-games.
- **Editor**: scratch note editor persisted to `Documents\CrimsonToys-note.txt` with Notepad launch.
- **Media**: global media/volume key controls and quick streaming links.
- **Profiles**: export/import tweak states as `Documents\CrimsonToys-profile.tsv`.
- **Settings**: light/dark theme toggle, 8 accent presets, and about/safety notes.
- **CLI**: companion headless diagnostics entry point (`cli.exe`) supporting `info`, `apps`, `svc`, `power`, `startup`, `tweaks`, `clean`, and `debug`.

### Changed
- Renamed the project from **BloodToys** to **CrimsonToys**.
