# IMC Fix

[![Platform](https://img.shields.io/badge/Windows%2011-24H2%20Ready-0078D4?logo=windows11&logoColor=white)](https://windhawk.net/)
[![Windhawk Mod](https://img.shields.io/badge/Windhawk-x86--64-5B21B6)](https://windhawk.net/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E.svg)](./LICENSE)

A refined, performance-tuned fork of **Island Media Controls** (originally by [usho](https://github.com/usho-lear)) for [Windhawk](https://windhawk.net/).

Brings a Dynamic Island-style media hub directly to the Windows 11 taskbar with active track info, artwork, live WASAPI audio visualizers, per-app volume control, and an expandable glass player.

---

## Highlights

### UI & Visual Polish
- **Unified iOS-inspired glass player:**
  - **Fullsize:** Seamless single glass card with large rounded album art, 6-bar live waveform visualizer (synced with the track title color), solid-material vector transport controls, and an iOS-style volume bar.
  - **Compact:** Scaled-down single-card layout with compact waveform, seekable progress bar, and volume control.
  - **Side expansion:** Taskbar-side quick transport controls using matching solid-material vector glyphs.
- **Live WASAPI audio visualizers:** Centered 3-bar white meter on the taskbar and 6-bar waveform in the expanded player driven by real-time `IAudioMeterInformation`, settling cleanly to a flat horizontal line when paused.
- **Dynamic island width:** Auto-fits the taskbar island width (`75%`–`200%`) to the active song title with smooth transitions (optional fixed-width mode available).
- **Clean typography:** Uses **Inter** with automatic fallback to `Segoe UI Variable Text`.

### Usability & Controls
- **Click-to-open player:** Click the album artwork, track title, or artist name in the expanded popup to immediately bring the active media player to the foreground — including apps minimized to the system tray (Win32, Electron/Tauri, and Store/UWP).
- **Per-app volume control:** Adjusts the active player's own Windows audio mixer session (`IAudioSessionManager2` / `ISimpleAudioVolume`) with mute/unmute toggle and automatic fallback to system volume when no session is active.
- **Screenshot-friendly glass backdrop:** Automatically freezes the live WGC glass frame and temporarily lifts `WDA_EXCLUDEFROMCAPTURE` when pressing `PrtScr` / `Fn+PrtScr` or `Win+Shift+S`, so the popup stays visible in screenshots without visual feedback loops.
- **Media source filter:** Prioritize or isolate dedicated music apps (built-in support for Spotify, Apple Music, `ytm-rs`, YouTube Music, Tidal, MusicBee, foobar2000, Cider, Zing MP3, etc., plus custom app names) so browser videos don't hijack the island.

### Compatibility & Stability
- **Windows 11 24H2 (`26100.8106+`) support:** Automatically falls back to hooking `TaskbarFrame::OnPointerMoved` in `Taskbar.View.dll` when `Taskbar.pdb` symbols are unavailable on the Microsoft Symbol Server.
- **Smooth, stutter-free transitions:** Eliminates expand flicker on Liquid Glass/Acrylic backdrops, decouples title/artist slide transitions from artwork crossfades, and removes redundant per-frame CPU bitmap work during track switches.
- **Hardened Explorer stability:** Guards against null WinRT GSMTC objects (`GetPlaybackInfo`, `Controls`, `GetTimelineProperties`, `TryGetMediaPropertiesAsync`) when background media sessions close unexpectedly.

---

## Installation

### Option 1 — Windhawk UI
1. Install [Windhawk](https://windhawk.net/) (2.0 or later recommended).
2. *(Optional, recommended)* Install the [Inter](https://github.com/rsms/inter/releases) font for all users.
3. Open Windhawk → **Create a new mod** → paste [`imc-fix.wh.cpp`](./imc-fix.wh.cpp) → click **Compile mod**.
4. Hover your cursor over the Windows 11 taskbar once to attach the island (required when using the 24H2 `Taskbar.View.dll` fallback).

### Option 2 — Windhawk CLI
```powershell
& "C:\Program Files\Windhawk\windhawk-cli.exe" mod install --file .\imc-fix.wh.cpp
```

---

## Configuration

Open the mod's **Settings** tab in Windhawk to customize:

| Section | Key Options |
| --- | --- |
| **Layout and appearance** | Display mode (`Fullsize`, `Compact`, `Side expansion`), taskbar placement, surface material (`Liquid Glass`, `Acrylic`, `Mica-like`, `Transparent`), cover fallback, album-color wash |
| **Animation and behavior** | Media source filter & custom music apps, hide when no media, popup expansion direction, feedback lighting, animation speed, hover scale |
| **Advanced settings** | Dynamic vs. fixed island width, auto-size to taskbar thickness, manual dimensions/margins, expanded player size, corner radius, shadow depth & opacity |

---

## Credits

- Original **Island Media Controls** mod by [usho](https://github.com/usho-lear).
- Forked, fixed, and maintained by [hwngnguyxn7k](https://github.com/hwngnguyxn7k).

## License

Released under the [MIT License](./LICENSE).
