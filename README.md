# IMC Fix

A forked and enhanced build of **Island Media Controls** (v1.0.15 by [usho](https://github.com/usho-lear)) for [Windhawk](https://windhawk.net/).

Brings a Dynamic Island-style media hub to the Windows 11 taskbar with active track info, artwork, live audio visualizer, playback progress, and an expandable player with volume control.

## Fixes & Enhancements (`v1.2.3`)

- **Windows 11 24H2 (`26100.8106+`) compatibility:** Automatically falls back to hooking `TaskbarFrame::OnPointerMoved` in `Taskbar.View.dll` when `Taskbar.pdb` symbols are unavailable on the Microsoft Symbol Server.
  > **Note:** After recompiling or restarting Explorer, move your cursor over the taskbar once to trigger the fallback hook.
- **Flicker-free expand & smoother animations:** Fixes the 1-frame flash in Fullsize mode (both opening handoff and WGC backdrop overlay resize), refines popup spring physics at high refresh rates, and adds GPU-accelerated WinUI Composition show/hide animations on the taskbar.
- **Dynamic island width:** Adds an **Island width mode** option (`Advanced → Island width mode`) that auto-fits the island width (`75%`–`200%`) to the song title with smooth transitions when tracks change.
- **Real-time audio visualizer:** 3-bar audio level meter beside the album cover reading live system audio peak via WASAPI (`IAudioMeterInformation`), with automatic recovery after fullscreen overlays/screenshots (`Fn+PrtScr`, games, etc.).
- **Expanded player volume control:** Mute/unmute toggle and live-synced volume slider at the bottom of the expanded player (supports both **Fullsize** and **Compact** layouts) via `IAudioEndpointVolume`.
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
