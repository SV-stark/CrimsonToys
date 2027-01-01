# Changelog

All notable changes to **CrimsonToys** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
