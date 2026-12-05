# IMC Fix

A forked and enhanced build of **Island Media Controls** (originally by [usho](https://github.com/usho-lear)) for [Windhawk](https://windhawk.net/).

Brings a Dynamic Island-style media hub to the Windows 11 taskbar with active track info, artwork, live audio visualizers, playback controls, and an expandable player.

## Features & Fixes

- **Windows 11 24H2 (`26100.8106+`) compatibility:** Automatically falls back to hooking `Taskbar.View.dll` when `Taskbar.pdb` symbols are unavailable.
  > **Note:** After recompiling or restarting Explorer, move your cursor over the taskbar once to attach the island.
- **iOS-inspired unified UI:**
  - **Fullsize:** Seamless single glass card with large rounded album art, live 6-bar waveform visualizer, playback controls, and an iOS-style volume bar.
  - **Compact:** Scaled-down layout matching Fullsize with compact waveform, progress bar, and volume control.
  - **Side expansion:** Unified `Solid material` vector transport buttons matching Fullsize and Compact.
- **Smooth, flicker-free animations:** Eliminates expand flicker on glass/acrylic backdrops, refines spring physics, and adds GPU-accelerated taskbar show/hide transitions.
- **Dynamic island width:** Auto-fits the taskbar island width to the song title with smooth transitions (optional fixed-width mode available).
- **Live audio visualizers & volume control:** Real-time WASAPI audio peak visualizers (centered 3-bar on taskbar, 6-bar waveform in expanded player) and live-synced system volume/mute controls.
- **Media source filter:** Prioritize or isolate music apps (with built-in support for common players plus a custom app list) so browser videos and movies don't hijack the island.
- **Clean typography & streamlined settings:** Uses the **Inter** font (fallback to `Segoe UI Variable Text`) with simplified, focused settings.

## Installation

1. Install [Windhawk](https://windhawk.net/) (2.0 or later recommended).
2. *(Optional, recommended)* Install the [Inter](https://github.com/rsms/inter/releases) font (for all users).
3. In Windhawk, click **Create a new mod**, paste [`imc-fix.wh.cpp`](./imc-fix.wh.cpp), and click **Compile mod**.
4. Hover your cursor over the Windows 11 taskbar once to attach the island.

## Credits

- Original mod **Island Media Controls** by [usho](https://github.com/usho-lear).
- Maintained by [hwngnguyxn7k](https://github.com/hwngnguyxn7k).

## License

[MIT](./LICENSE)
