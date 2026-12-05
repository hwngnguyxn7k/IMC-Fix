# IMC Fix

A forked and enhanced build of **Island Media Controls** (v1.0.15 by [usho](https://github.com/usho-lear)) for [Windhawk](https://windhawk.net/).

Brings a Dynamic Island-style media hub to the Windows 11 taskbar with active track info, artwork, live audio visualizer, playback progress, and an expandable player with volume control.

## Fixes & Enhancements (`v1.3.0`)

- **iOS-inspired unified UI (`v1.3.0`):**
  - **Fullsize:** Seamless single glass card layout with large rounded album art, a live **6-bar audio waveform visualizer** aligned beside the track title/artist, and an iOS-style volume bar with low/mute and high speaker controls.
  - **Compact:** Redesigned proportionally based on the Fullsize layout with compact 6-bar waveform, full-width progress bar, and dual-speaker volume bar.
  - **Side expansion:** Unified transport buttons using the same crisp `Solid material` vector glyphs as Fullsize and Compact.
- **Windows 11 24H2 (`26100.8106+`) compatibility:** Automatically falls back to hooking `TaskbarFrame::OnPointerMoved` in `Taskbar.View.dll` when `Taskbar.pdb` symbols are unavailable on the Microsoft Symbol Server.
  > **Note:** After recompiling or restarting Explorer, move your cursor over the taskbar once to trigger the fallback hook.
- **Flicker-free expand & smoother animations:** Fixes the 1-frame flash in Fullsize mode (both opening handoff and WGC backdrop overlay resize), refines popup spring physics at high refresh rates, and adds GPU-accelerated WinUI Composition show/hide animations on the taskbar.
- **Dynamic island width:** Adds an **Island width mode** option (`Advanced → Island width mode`) that auto-fits the island width (`75%`–`200%`) to the song title with smooth transitions when tracks change.
- **Real-time audio visualizer:** Live system audio peak meter via WASAPI (`IAudioMeterInformation`) on both the taskbar island (3 bars) and expanded player (6-bar waveform), with automatic recovery after fullscreen overlays/screenshots (`Fn+PrtScr`, games, etc.).
- **Expanded player volume control:** Live-synced system volume slider with mute/unmute and volume-up speaker buttons via `IAudioEndpointVolume`.
- **Clean typography:** Uses the **Inter** font (with automatic fallback to `Segoe UI Variable Text`).
- **Streamlined settings:** Removes unused experimental ripple, elastic overshoot, button-style variations (defaults cleanly to `Solid material`), hover smoothing, and capturable static-backdrop toggles.

## Installation

1. Install [Windhawk](https://windhawk.net/) (2.0 or later recommended).
2. *(Optional, recommended)* Install the [Inter](https://github.com/rsms/inter/releases) font (for all users) for the intended typography.
3. In Windhawk, click **Create a new mod**, replace the source code with [`imc-fix.wh.cpp`](./imc-fix.wh.cpp), and click **Compile mod**.
4. Hover your cursor over the Windows 11 taskbar once to attach the island.

## Credits

- Original mod **Island Media Controls** by [usho](https://github.com/usho-lear).
- Fixes & enhancements maintained by [hwngnguyxn7k](https://github.com/hwngnguyxn7k).

## License

[MIT](./LICENSE)
