# CrimsonToys

**CrimsonToys** is a native Windows 10/11 control center written entirely in the [Blood](https://github.com/anomalyco/blood) programming language (built against Blood `0.0.30`). It is a from-scratch counterpart to **Wintoys**, built on Blood's first-party `ui` toolkit — Win32 + Direct3D 12 + DirectWrite — with direct Win32 FFI for system access. No Electron, no .NET, no GTK/Qt, no web view.

The shipped `CrimsonToys.exe` is a single 1.9 MB native binary with no runtime dependencies.

---

## Highlights

- **Pure Blood** — application logic, UI, registry I/O, process control and games are all written in Blood.
- **Native rendering** — Blood `pkg/ui` (Win32 windowing, Direct3D 12 rendering, DirectWrite text) with a custom dark/light theme.
- **Direct Win32 FFI** — registry (`advapi32`), memory/CPU/disk/power telemetry (`kernel32`), shell launch (`shell32`), media keys (`user32`).
- **Data-driven tweaks** — a catalog of 59 registry tweaks across 8 categories with live read-back state and profile export/import.
- **Headless diagnostics** — a companion CLI entry point (`cli.exe`) reports system info, apps, services, power plans, startup items, tweaks and cleaner sizes.
- **Built-in extras** — mini-games and scratch editor alongside the Wintoys-style pages.

---

## Pages / Feature Overview

### 1. Home
Live dashboard with:
- OS name, display version and build (`UBR`), computer name, user, administrator status.
- CPU model and logical thread count, GPU name from the display adapter registry class.
- RAM total/free/load percentage, system drive free/total space, average CPU usage from `GetSystemTimes` samples.
- Uptime, battery percentage and AC/battery state, pending-reboot detection (CBS and Windows Update keys).
- **Health Score (0–100)** derived from memory load, disk free percentage, pending reboot and uptime.
- Quick actions: Task Manager, Display/Windows Update/Sound/Network/Startup apps/About settings pages, and DNS flush.

### 2. Apps
- Enumerates installed applications from:
  - `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall`
  - `HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall`
  - `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall`
- Skips hidden system components (`SystemComponent=1`) and child/patch entries (`ParentKeyName`).
- Shows name, version, publisher, estimated size and install location.
- Alphabetical filter tabs (`All`, `A–D`, `E–H`, `I–L`, `M–P`, `Q–T`, `U–Z`, `#`) and paginated list.
- **Uninstall** launches the vendor's own `UninstallString` via the Windows shell — CrimsonToys never deletes application files itself.

### 3. Services
- Enumerates Windows services (`Win32_Service` via CIM) with name, display name, state, start mode and description.
- Filter by `All`, `Running`, `Stopped`.
- Actions per service: **Start**, **Stop**, **Restart**, and set startup mode to **Auto**, **Manual** or **Disabled** (`sc.exe`).
- Note: controlling services requires an elevated (administrator) process; without elevation the action result is reported in the sidebar status line.

### 4. Boost
- **Power plans** — lists all schemes from `powercfg /list`, highlights the active plan, switches plans with `powercfg /setactive`, and can add the hidden **Ultimate Performance** scheme (`powercfg -duplicatescheme`).
- **Startup apps** — enumerates `Run` entries from `HKCU`, `HKLM` and `HKLM\WOW6432Node`.
- **Reversible disable** — disabling a startup item moves its value into a CrimsonToys backup key under `HKCU\Software\CrimsonToys\DisabledRun`; enabling restores it and removes the backup value.

### 5. Health
- Health score breakdown with contributing factors.
- **Disk cleaner** with six targets:
  1. User temp files
  2. Windows temp files
  3. Recycle Bin
  4. Windows Update download cache
  5. Delivery Optimization cache
  6. Explorer thumbnail cache
- **Scan cleaner** measures target sizes (PowerShell disk walk; may take a few seconds and briefly block the UI); each target can then be cleaned individually and re-measured.
- **System maintenance**:
  - Run `sfc /scannow` in an elevated console.
  - Run `DISM /Online /Cleanup-Image /RestoreHealth` in an elevated console.
  - Flush DNS cache (`ipconfig /flushdns`).

### 6. Tweaks
59 curated registry tweaks across 8 categories:

| Category | Examples |
|---|---|
| **Ads & Suggestions** | Start menu suggestions, Settings suggestions, welcome experience, lock screen tips/ads, recommendations, account notifications |
| **Privacy** | Advertising ID, feedback requests, location/camera/microphone capability consent, activity history policies, telemetry policy, tailored experiences, search history |
| **Taskbar & Start** | Widgets button, Chat icon, search box mode, search highlights, Bing web search, Task View button, taskbar alignment |
| **Explorer** | Hidden files, file extensions, clock seconds, Snap Assist, OneDrive notifications, long path support |
| **Desktop & Visuals** | Dark mode for apps/Windows, transparency effects, window animations |
| **Gaming** | Game Mode, Game DVR recording, Game DVR app capture, Game Bar startup panel |
| **System** | Power throttling, Storage Sense, Delivery Optimization P2P, NumLock at boot, Sticky Keys shortcut, Memory Integrity (HVCI), Remote Assistance |
| **Search & AI** | Cortana policy, web results in search, Windows Copilot, Recall policy |

Each tweak shows a title, description, `[admin]` marker where applicable, and a toggle reflecting the current value read back from the registry. Both DWORD and string tweaks are supported.

### 7. Games
- **Tic-Tac-Toe** — full win/draw detection, clickable 3×3 board, new-game reset.
- **Guess the Number** — secret 1–20, higher/lower hints, attempt counter, new-number reset.
- **Reaction Test** — randomized delay (1.2–3.0 s), millisecond timing, early-click detection, best score tracking.

### 8. Editor
- Single-line scratch note field with **Save note**, **Load note** and **Open Notepad**.
- Persists to `%USERPROFILE%\Documents\CrimsonToys-note.txt`.

### 9. Media
- System **Volume Down / Volume Up / Mute** and **Previous / Play-Pause / Next / Stop** via virtual media key injection (works with whichever player has focus).
- Quick links: YouTube, YouTube Music, Spotify, Netflix, Prime Video, Twitch.

### 10. Profiles
- **Export profile** writes the on/off state of all 59 tweaks as TSV to `%USERPROFILE%\Documents\CrimsonToys-profile.tsv`.
- **Import profile** applies that file back to the registry and re-reads the resulting state.
- **Re-read tweak status** refreshes the UI from the live registry.

### 11. Settings
- About panel with OS build and administrator status.
- **Light / dark theme** toggle.
- Notes on elevation and safety behaviour.

---

## Running

### Requirements
- Windows 10 or Windows 11 (x86-64).
- Prebuilt binary: none beyond the OS.
- To rebuild: [Blood](https://github.com/anomalyco/blood) `0.0.30` on `PATH`. Package dependencies are declared in `package.blood`:
  - `ui` (with `--allow-ffi` and `--allow-callback blood_ui_live_relayout_cb`)
  - `ui.desktop` (with `--allow-ffi`)

### Run the GUI
```powershell
.\CrimsonToys.exe
```

Open directly on a specific page (0–10):
```powershell
.\CrimsonToys.exe 5     # opens Tweaks
```

Page indices: `0 Home`, `1 Apps`, `2 Services`, `3 Boost`, `4 Health`, `5 Tweaks`, `6 Games`, `7 Editor`, `8 Media`, `9 Profiles`, `10 Settings`.

### Build from source
```powershell
cd D:\CrimsonToys
blood check
blood build crimsontoys.main -o CrimsonToys.exe
blood build crimsontoys.cli.main -o cli.exe
```

### Administrator note
CrimsonToys runs as a normal user by default. To use HKLM tweaks, service control, SFC/DISM or full cache cleanup, launch it elevated:
```powershell
Start-Process .\CrimsonToys.exe -Verb RunAs
```
Without elevation:
- HKCU tweaks still apply.
- HKLM tweaks report `Write failed - run as administrator for HKLM tweaks`.
- Service/sc actions report the error from `sc.exe`.
- SFC/DISM use `runas` and prompt via UAC; cancelling UAC is reported in the status line.

---

## Headless CLI (`cli.exe`)

The CLI entry point is useful for scripting and diagnostics:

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

The CLI runs without the UI layer and needs no window.

---

## Project Layout

| File | Purpose |
|---|---|
| `main.blood` | GUI entry point; provides Win32 services and runs `ui.run` |
| `app.blood` | `State`, `Msg`, page rendering, update logic, games, tweaks handlers |
| `platform.blood` | High-level Windows operations: system info, apps, services, power plans, startup, cleaner, media, URLs |
| `win.blood` | Win32 FFI bindings (registry, kernel telemetry, shell, media keys), UTF-16 helpers, `@repr(C)` structs |
| `tweaks.blood` | Data-driven tweak definitions, categories and read/write helpers |
| `cli.blood` | Headless diagnostic entry (`crimsontoys.cli.main`) |
| `package.blood` | Blood package manifest: deps, FFI symbols, linked libraries (`advapi32`, `kernel32`, `shell32`, `user32`), Windows metadata |

### Architecture notes
- **UI is declarative per frame** — `draw(State, View<Msg>)` renders from state only; all side effects happen in `handle(State, Msg, Cmds<Msg>)`.
- **Deferred work** — live Home telemetry uses `cmds.after(1s, .Tick)` and the reaction test schedules its delayed `ReactGo` the same way.
- **FFI safety** — registry string values are decoded from UTF-16LE properly (including surrogate pairs); registry APIs use flat `@ptr` buffers for mutable byte output.
- **No hidden mutations** — uninstallers are launched as-is; startup disabling is backed up under `HKCU\Software\CrimsonToys\DisabledRun`; profile import/export uses explicit user-triggered files in Documents.

---

## Known Limitations / Roadmap

CrimsonToys implements a working core of Wintoys features, but it is not yet a 100% feature-for-feature clone:

- No automatic UAC relaunch yet; administrator actions require launching elevated.
- Tweaks catalog has 59 curated entries, not the hundreds in Wintoys; preset profiles (Gaming/Work/Minimal) are not implemented.
- No AI assistant page, driver/battery detail views, startup impact analysis, app repair/move operations, restore points, ISO tools or advanced system repair features.
- Editor is single-line (Note field); a multi-line editor and arbitrary file open/save are future work.
- Media page injects media keys and opens streaming sites; there is no embedded player or YouTube downloader.
- Cleaner size scan is synchronous PowerShell disk walking and may stall the UI briefly while measuring.
- Apps and Services lists are snapshots refreshed on demand (Services rescan ~1–2 s due to CIM query).

---

## License

[MIT](LICENSE) © 2027 suyas
