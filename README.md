# PS4 Launcher

**A completed personal PS4-style game launcher for Windows.**

[Project status](#project-status) · [Features](#features) · [Screenshots](#screenshots) · [Verification and limits](#verification-and-limits) · [Technology](#technology) · [Disclaimer](#disclaimer) · [License](LICENSE)

> **This is not a PS4 emulator.** It launches regular Windows games from a custom PlayStation-style shell.

![PS4 Launcher library](screenshots/02-library.jpg)

## Project status

- **Completed as a personal project and frozen indefinitely.** This repository records the finished personal snapshot; it is not an active development branch.
- **Showcase only.** Source code, builds, API keys, user data and proprietary assets are not published here.
- **No public release date.** A public version is not currently scheduled. It would require general-hardware optimization, broader display/controller acceptance, packaging and a separate rights review.
- **Tuned for one machine.** The current build targets its owner's Windows 11 PC, controller setup and NVIDIA hardware. It is not presented as a portable release for every PC.

## Features

### Library and game pages

- A horizontal PS4-style library with animated selection, covers, artwork and a controller-first footer.
- Game Hub pages with overview, details, genres, developer, publisher, release date, playtime and last launch.
- A native Options panel for renaming, cover/background selection, EXE path, launch arguments and removal from the library.
- Keyboard and gamepad navigation share the same focus, hold, Tab and Back rules. Mouse and touch deliberately do not control the interface.

### Adding games and metadata

- A built-in drive/folder/EXE browser, followed by edition search and a PS4-style loading screen.
- PlayStation editions come from PSN; IGDB remains the fallback for PC metadata.
- Automatic cover, artwork, background and description preparation.
- A versioned image cache with originals, screen-sized derivatives, transaction recovery and managed cleanup. Manual image choices are not overwritten automatically.

### What's New

- A PSN feed with new releases, monthly hits and library updates.
- Full game hubs with descriptions, metadata, galleries and a fullscreen screenshot viewer.
- Locally generated preview derivatives keep feed, hub and thumbnail decoding off the full-resolution originals.

### Original wave and color themes

- The background is a direct WebGL2 port of the openPS4 renderer using PS4 7.00 wave data: 9,664 vertices, 17,458 triangles, 96 bones, camera poses and a 266.67-second cycle.
- The wave starts under the black splash, lives on Welcome and in the library, and pauses during gameplay.
- Eight color themes use original PS4 7.00 theme assets with calibrated wave palettes. Video themes have been removed; the background is always the WebGL wave.

### Launch, return and input

- Windows game launch, window detection, focus return, two-phase return animation and automatic playtime tracking.
- Fresh neutral-to-PS/Home entry, XInput/browser controller priority and a read-only DS4 HID fallback for the owner's controller setup.
- Controller hot-swap, focus repair and input handoff are handled by the existing router; no controller-emulator bridge is bundled.
- Gameplay suspends gamepad polling and clock DOM work. Welcome audio buffers are released after entry, and a WebView2 memory target is requested during sustained game handoff.

### System and performance pages

- Profile and avatars, notifications, music/interface volume, Windows output device, display mode and launcher monitor.
- Windows startup integration and guarded desktop-hide mode; shutdown, restart, sleep and exit.
- A Performance page for NVIDIA FPS limits, DLSS presets, DLSS version, update and restore through the NvidiaGameProfiler CLI bridge.
- Notifications use the private temporary WebView2 profile, so history is session-local rather than persistent across normal launches.

## Screenshots

### Welcome and library

| Welcome | Library |
|:---:|:---:|
| ![Welcome](screenshots/01-welcome.jpg) | ![Library](screenshots/02-library.jpg) |

### Game Hub and Options

| Game page | Options |
|:---:|:---:|
| ![Game page](screenshots/03-game-page.jpg) | ![Options menu](screenshots/04-options.jpg) |

### NVIDIA performance

| Performance | DLSS presets |
|:---:|:---:|
| ![Performance](screenshots/05-performance.jpg) | ![DLSS presets](screenshots/06-performance-dlss.jpg) |

| FPS modes |
|:---:|
| ![FPS modes](screenshots/07-performance-fps.jpg) |

### Adding a game

| File browser | System loading screen |
|:---:|:---:|
| ![File browser](screenshots/08-add-files.jpg) | ![Adding a game](screenshots/09-add-loading.jpg) |

| Edition search |
|:---:|
| ![Edition search](screenshots/10-add-editions.jpg) |

### Covers and backgrounds

| Cover sources | Cover picker |
|:---:|:---:|
| ![Cover sources](screenshots/11-cover-sources.jpg) | ![Cover picker](screenshots/12-cover-picker.jpg) |

| Background picker |
|:---:|
| ![Background picker](screenshots/13-background-picker.jpg) |

### What's New

| PSN feed | Game hub |
|:---:|:---:|
| ![What's New feed](screenshots/14-whats-new-feed.jpg) | ![What's New hub](screenshots/15-whats-new-hub.jpg) |

### Notifications and keyboard

| Notification history | Toast |
|:---:|:---:|
| ![Notifications](screenshots/23-notifications.jpg) | ![Notification toast](screenshots/16-notification-toast.jpg) |

| On-screen keyboard |
|:---:|
| ![On-screen keyboard](screenshots/24-on-screen-keyboard.jpg) |

### Profile and system pages

| Profile | Sound |
|:---:|:---:|
| ![Profile](screenshots/17-profile.jpg) | ![Sound](screenshots/18-sound.jpg) |

| Displays | Startup |
|:---:|:---:|
| ![Displays](screenshots/19-displays.jpg) | ![Startup](screenshots/20-startup.jpg) |

| Power | Themes |
|:---:|:---:|
| ![Power](screenshots/21-power.jpg) | ![Themes](screenshots/22-themes.jpg) |

## Verification and limits

The final personal source passed targeted launcher checks for cover selection, keyboard/gamepad input, Welcome-to-library handoff, adding games, launch/return ordering, background work and preview generation. On 29 November 2026, the 39 cover-picker scenarios and the focused input-regression suite passed without reported JS errors. Native WebView2 trials also covered window focus, return, playtime persistence and in-game resource behavior.

This is a personal-use snapshot, not a public-release certification:

- Long real-game sessions, Alt-Tab behavior and first usable input still need owner acceptance.
- Physical-controller reconnect and sleep/resume remain hardware-specific acceptance items.
- Live NVIDIA profile writes, multi-monitor changes and desktop recovery require their own real-machine checks.
- The previous packaged candidate is superseded by later source fixes; no new portable package is published.

<details>
<summary>Privacy and publication boundary</summary>

- The default WebView2 profile is private and temporary.
- <code>config.json</code>, game libraries, state, logs, caches, recordings, proprietary firmware assets and local paths are not part of this repository.
- Screenshots show the interface, the owner's chosen profile label and game artwork; they do not publish source files, credentials, full local paths or private caches.

</details>

## Technology

Python, pywebview and Microsoft Edge WebView2; HTML/CSS/JavaScript without a frontend build step. The wave uses WebGL2 and the directly ported openPS4 renderer. Metadata and images use PSN, IGDB, Steam and SteamGridDB. NVIDIA performance settings use the NvidiaGameProfiler 2.1 CLI bridge.

The launcher UI is Russian. The 1920×1080 scene is scaled as a whole, but broad resolution and DPI acceptance is not claimed.

## Disclaimer

This personal, non-commercial project is not affiliated with or endorsed by Sony Interactive Entertainment. PlayStation, PS4 and DualShock are trademarks of their respective owners. It is not a PS4 emulator.

Game artwork, audio, firmware-derived assets and other third-party materials belong to their respective owners. They are shown only as part of this personal showcase. Any future public build requires a separate review of redistribution rights; permission from the project owner does not replace permission from the rights holders.
