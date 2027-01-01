<h1 align="center">CrimsonToys</h1>

<p align="center"><b>A native Windows 10/11 control center written entirely in Blood.</b></p>

<p align="center">
  <a href="https://github.com/SV-stark/CrimsonToys/releases"><img src="https://img.shields.io/badge/release-v0.0.2-c41224?style=flat&colorA=111111&colorB=c41224" alt="Release"></a>
  <img src="https://img.shields.io/badge/platform-Windows_10%2F11-c41224?style=flat&colorA=111111&colorB=c41224" alt="Windows 10/11">
  <img src="https://img.shields.io/badge/GUI-2.17_MB-c41224?style=flat&colorA=111111&colorB=c41224" alt="GUI Size">
  <img src="https://img.shields.io/badge/CLI-0.75_MB-c41224?style=flat&colorA=111111&colorB=c41224" alt="CLI Size">
  <img src="https://img.shields.io/badge/tweaks-59_curated-c41224?style=flat&colorA=111111&colorB=c41224" alt="59 Tweaks">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.30-c41224?style=flat&colorA=111111&colorB=c41224" alt="Blood 0.0.30"></a>
  <a href="#license"><img src="https://img.shields.io/badge/license-MIT-111111?style=flat&colorA=111111&colorB=c41224" alt="MIT License"></a>
</p>

**CrimsonToys** is a from-scratch native counterpart to **Wintoys** built in the [Blood](https://github.com/anomalyco/blood) programming language (`0.0.30`) with [PoraUI](https://github.com/Porabuild/PoraUI) (`v0.4.0`) on Blood's first-party `ui` toolkit (Win32 + Direct3D 12 + DirectWrite) and direct Win32 FFI. No Electron, no .NET, no GTK/Qt, no WebView.

<table>
<tr>
<td width="33%" valign="top">
<b>Pure Blood + Direct Win32</b><br>
Application logic, UI, registry I/O, process control and mini-games written in Blood with direct <code>advapi32</code>, <code>kernel32</code>, <code>shell32</code> and <code>user32</code> FFI.<br>
<a href="#pages">Pages</a>
</td>
<td width="33%" valign="top">
<b>2.17 MB GUI · 0.75 MB CLI</b><br>
Single standalone native Windows binary with zero runtime dependencies, plus a companion headless CLI for scripting and diagnostics.<br>
<a href="#headless-cli">Headless CLI</a>
</td>
<td width="33%" valign="top">
<b>Safe &amp; Reversible</b><br>
No telemetry, no hidden mutations. Uninstall launches vendor uninstallers only, and disabled startup items are backed up for clean restoration.<br>
<a href="#safety-and-privacy">Safety &amp; Privacy</a>
</td>
</tr>
</table>

<p align="center">
  <a href="#quick-start">Quick Start</a> ·
  <a href="#comparison">vs Wintoys</a> ·
  <a href="#pages">Pages</a> ·
  <a href="#headless-cli">CLI</a> ·
  <a href="#safety-and-privacy">Safety</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#contributing">Contributing</a> ·
  <a href="#license">License</a>
</p>

---

## Quick Start

### Requirements
- **Running:** Windows 10 or Windows 11 (x86-64) — no additional runtimes required.
- **Building from source:** [Blood](https://github.com/anomalyco/blood) `0.0.30` on `PATH`. Dependencies declared in `package.blood`:
  - `ui`, `ui.app`, `ui.desktop` (`--allow-ffi`, `blood_ui_live_relayout_cb`)
  - `poraui.core`, `poraui.theme`, `poraui` (`v0.4.0`)

### Run the GUI
```powershell
.\CrimsonToys.exe
```

Open directly on a specific page (`0`–`10`):
```powershell
.\CrimsonToys.exe 5     # opens Tweaks
.\CrimsonToys.exe 0 light   # opens Home in light theme
```

Page indices: `0 Home`, `1 Apps`, `2 Services`, `3 Boost`, `4 Health`, `5 Tweaks`, `6 Games`, `7 Editor`, `8 Media`, `9 Profiles`, `10 Settings`.

### Build from source
```powershell
blood check
blood build crimsontoys.main -o CrimsonToys.exe
blood build crimsontoys.cli.main -o cli.exe
```

### Administrator note
CrimsonToys runs as a normal user by default. For `HKLM` tweaks, service control, SFC/DISM, or full cache cleanup, launch elevated:
```powershell
Start-Process .\CrimsonToys.exe -Verb RunAs
```

Without elevation:
- `HKCU` tweaks still apply.
- `HKLM` tweaks report `Write failed - run as administrator for HKLM tweaks`.
- Service/`sc` actions report the error returned by `sc.exe`.
- SFC/DISM invoke `runas` and prompt via UAC (cancelling is reported in the status line).

---

## Comparison

Honest feature-by-feature comparison between **CrimsonToys (`v0.0.2`)** and **Wintoys**:

| Category | **CrimsonToys (`v0.0.2`)** | **Wintoys** |
| :--- | :--- | :--- |
| **Language & Runtime** | Pure [Blood](https://github.com/anomalyco/blood) (`0.0.30`), native machine code, zero runtime dependencies | C# / .NET + Windows App SDK |
| **UI Stack** | PoraUI (`v0.4.0`) on Blood `ui` (Win32 + Direct3D 12 + DirectWrite) | WinUI 3 (Fluent Design, Mica / Acrylic) |
| **Distribution** | Standalone `2.17 MB` portable `.exe` (+ `0.75 MB` CLI) | Microsoft Store (requires Windows App SDK / .NET runtime) |
| **License & Source** | Open source (**MIT**) — full source included | Closed source, freemium (free core + paid in-app upgrades) |
| **Telemetry / Accounts** | None — 100% local | Microsoft Store ecosystem |
| **Headless CLI** | Yes (`cli.exe`: `info`, `apps`, `svc`, `power`, `startup`, `tweaks`, `clean`, `debug`) | GUI-only |
| **Home / Dashboard** | OS/build, CPU/threads, GPU, RAM, disk, uptime, battery/AC, pending reboot, Health Score (`0–100`), quick actions | Real-time telemetry, system specs (incl. TPM / Secure Boot), quick info |
| **Apps / Uninstaller** | Lists Win32 `HKLM`/`WOW6432`/`HKCU` apps, alphabetical filter, pagination, vendor `UninstallString` only | Win32 + Microsoft Store / pre-installed system apps, repair/move/uninstall |
| **Services Manager** | CIM listing, `All`/`Running`/`Stopped` filter, Start/Stop/Restart/Auto/Manual/Disabled (`sc.exe`) | Service listing with descriptions and safe disable guidance |
| **Power & Startup** | Power plan switching + Ultimate Performance unlock; reversible `Run` backup in `HKCU\Software\CrimsonToys\DisabledRun` | Power plans, HAGS/game boosts, startup manager with impact analysis |
| **Health & Repair** | 6-target disk cleaner, Health Score breakdown, `sfc /scannow`, `DISM /RestoreHealth`, DNS flush | Storage/junk cleaner, SFC/DISM, restore points, diagnostics, advanced repair tools |
| **Tweaks Catalog** | **59** curated registry tweaks across 8 categories with live read-back | Broader catalog with Microsoft Docs links, context menu & AI/Copilot controls |
| **Profiles (Export/Import)** | TSV export/import (`Documents\CrimsonToys-profile.tsv`) + live re-read | Custom tweak profiles + preset configurations |
| **Themes & Personalization** | Light/dark toggle + 8 PoraUI accent families | Native Windows 11 light/dark + Mica/Acrylic |
| **Elevation Model** | Runs unelevated by default; UAC/elevation required for `HKLM`, services, SFC/DISM | Integrated elevation prompts for admin operations |
| **Built-in Extras** | 3 mini-games (Tic-Tac-Toe, Guess the Number, Reaction Test), scratch Editor, global Media keys & links | Focused strictly on system utilities |

> **Bottom line:** **Wintoys** is more mature today for Windows Store app removal, deeper repair tools, and a larger tweak catalog. **CrimsonToys** is a tiny, open-source, zero-dependency pure-Blood portable binary with a companion headless CLI, transparent source code, and zero telemetry.

---

## Pages

| Page | Summary |
| :--- | :--- |
| **0 · Home** | Live dashboard: OS name/version/build (`UBR`), hostname, user, admin status, CPU/threads, GPU, RAM load, system drive free space, CPU usage (`GetSystemTimes`), uptime, battery/AC state, pending-reboot detection, **Health Score (0–100)**, and quick actions (Task Manager, Settings pages, DNS flush). |
| **1 · Apps** | Lists installed apps from `HKLM`, `HKLM\WOW6432Node`, and `HKCU` `Uninstall` keys (skipping `SystemComponent=1` and patch entries). Alphabetical filters (`All`, `A–D` … `#`), pagination, and vendor `UninstallString` launch. |
| **2 · Services** | Enumerates `Win32_Service` via CIM with `All` / `Running` / `Stopped` filters. Start, Stop, Restart, and startup mode (`Auto`, `Manual`, `Disabled`) via `sc.exe`. |
| **3 · Boost** | Lists power plans (`powercfg /list`), switches active plan (`powercfg /setactive`), adds hidden **Ultimate Performance** (`powercfg -duplicatescheme`), and manages `Run` startup items with reversible backup. |
| **4 · Health** | Health score breakdown, 6-target disk cleaner (user temp, Windows temp, Recycle Bin, Windows Update cache, Delivery Optimization cache, Explorer thumbnails), plus `sfc /scannow`, `DISM /RestoreHealth`, and `ipconfig /flushdns`. |
| **5 · Tweaks** | 59 curated registry tweaks across 8 categories (DWORD & string) with `[admin]` markers and live registry read-back toggles. |
| **6 · Games** | Built-in **Tic-Tac-Toe**, **Guess the Number** (1–20), and **Reaction Test** (1.2–3.0 s random delay, ms timing, best score). |
| **7 · Editor** | Single-line scratch note persisted to `%USERPROFILE%\Documents\CrimsonToys-note.txt` with Save, Load, and Open Notepad. |
| **8 · Media** | Global volume and playback media key injection (Prev, Play/Pause, Next, Stop, Vol Up/Down, Mute) plus quick links (YouTube, YouTube Music, Spotify, Netflix, Prime Video, Twitch). |
| **9 · Profiles** | Export/import the on/off state of all 59 tweaks as TSV at `%USERPROFILE%\Documents\CrimsonToys-profile.tsv`, plus live registry re-read. |
| **10 · Settings** | About panel (OS build, admin status), **light/dark theme** toggle with 8 PoraUI accent families, and elevation/safety notes. |

<details>
<summary><b>Tweak catalog (59 tweaks across 8 categories)</b></summary>

<br>

| Category | Examples |
| :--- | :--- |
| **Ads & Suggestions** | Start menu suggestions, Settings suggestions, welcome experience, lock screen tips/ads, recommendations, account notifications |
| **Privacy** | Advertising ID, feedback requests, location/camera/microphone capability consent, activity history policies, telemetry policy, tailored experiences, search history |
| **Taskbar & Start** | Widgets button, Chat icon, search box mode, search highlights, Bing web search, Task View button, taskbar alignment |
| **Explorer** | Hidden files, file extensions, clock seconds, Snap Assist, OneDrive notifications, long path support |
| **Desktop & Visuals** | Dark mode for apps/Windows, transparency effects, window animations |
| **Gaming** | Game Mode, Game DVR recording, Game DVR app capture, Game Bar startup panel |
| **System** | Power throttling, Storage Sense, Delivery Optimization P2P, NumLock at boot, Sticky Keys shortcut, Memory Integrity (HVCI), Remote Assistance |
| **Search & AI** | Cortana policy, web results in search, Windows Copilot, Recall policy |

</details>

---

## Headless CLI

`cli.exe` (`0.75 MB`) runs without the UI layer for scripting and diagnostics:

```powershell
.\cli.exe info      # OS, host, CPU, RAM, disk, GPU, uptime, battery, health
.\cli.exe apps      # installed app count + first 10 entries
.\cli.exe svc       # service count + first 8 entries
.\cli.exe power     # power plans
.\cli.exe startup   # startup items
.\cli.exe tweaks    # tweak catalog with live on/off state
.\cli.exe clean     # cleaner target sizes in KB
.\cli.exe debug     # raw registry / PowerShell diagnostics
```

---

## Safety and Privacy

- **100% local:** No telemetry, no analytics, no accounts, and no background services.
- **No hidden mutations:** Uninstall always launches the vendor's own `UninstallString` — CrimsonToys never deletes application files itself.
- **Reversible startup disable:** Disabling a startup item moves its value into `HKCU\Software\CrimsonToys\DisabledRun`; re-enabling restores it and removes the backup entry.
- **Explicit user files:** Notes and tweak profiles are written only when requested, inside `%USERPROFILE%\Documents\` (`CrimsonToys-note.txt`, `CrimsonToys-profile.tsv`).
- **Least privilege:** Runs unelevated by default; admin actions report failure or request UAC explicitly.

---

## Architecture

<details>
<summary><b>Module layout (7 files)</b></summary>

<br>

| File | Purpose |
| :--- | :--- |
| `main.blood` | GUI entry point; provides Win32 services and launches `ui.app.run` |
| `app.blood` | `State`, `Msg`, PoraUI page rendering, update logic, games, and tweak handlers |
| `platform.blood` | High-level Windows operations: system info, apps, services, power plans, startup, cleaner, media, URLs |
| `win.blood` | Win32 FFI bindings (registry, kernel telemetry, shell, media keys), UTF-16 helpers, `@repr(C)` structs |
| `tweaks.blood` | Data-driven tweak definitions, categories, and registry read/write helpers |
| `cli.blood` | Headless diagnostic entry (`crimsontoys.cli.main`) |
| `package.blood` | Blood package manifest: deps, FFI symbols, linked libs (`advapi32`, `kernel32`, `shell32`, `user32`), Windows metadata |

**Design notes:**
- **Declarative UI per frame:** `draw(State, View<Msg>)` renders from state only; all side effects run in `handle(State, Msg, Cmds<Msg>)`.
- **Deferred work:** Live Home telemetry uses `cmds.after(1s, .Tick)`; the reaction test schedules its delayed `ReactGo` the same way.
- **FFI safety:** Registry strings decode UTF-16LE properly (including surrogate pairs); Win32 registry calls use flat `@ptr` buffers for mutable byte output.

</details>

---

## Roadmap

<details>
<summary><b>Current status &amp; planned improvements</b></summary>

<br>

- [x] Native Win32 + D3D12 + DirectWrite GUI with PoraUI dark/light themes and 8 accent presets
- [x] Live Home telemetry, Health Score, and quick settings actions
- [x] Installed apps enumeration & vendor uninstaller launch
- [x] Services manager (`sc.exe`) and power plan / reversible startup manager
- [x] 6-target disk cleaner + SFC / DISM / DNS flush
- [x] 59 curated registry tweaks across 8 categories with TSV profile export/import
- [x] Headless CLI entry (`cli.exe`)
- [ ] Optional automatic UAC relaunch for admin actions
- [ ] Expanded tweak catalog and built-in preset profiles (Gaming / Work / Minimal)
- [ ] Async cleaner disk scan so size measurement never stalls the UI
- [ ] Multi-line editor with arbitrary file open/save
- [ ] App repair/move actions, startup impact analysis, restore points, and driver/battery details
- [ ] Side-by-side binary size / RAM / launch-time benchmark table vs Wintoys and PowerToys

</details>

---

## Contributing

Contributions are welcome!

1. Run `blood check` after edits (and verify both `crimsontoys.main` and `crimsontoys.cli.main` build cleanly).
2. Keep registry and startup changes **reversible** and clearly mark `HKLM` / elevated operations.
3. Update [CHANGELOG.md](CHANGELOG.md) for user-visible changes.

---

## License

MIT © [SV-stark](https://github.com/SV-stark). See [LICENSE](LICENSE) for details.

- UI styling powered by **PoraUI** (`v0.4.0`) — see [`licenses/PoraUI-LICENSE.txt`](licenses/PoraUI-LICENSE.txt) and [`licenses/PoraUI-NOTICE.txt`](licenses/PoraUI-NOTICE.txt).
