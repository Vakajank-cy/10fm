<img src="icon.png" width="96" align="right">

# 10 FM

**Listen to 10 FM on your computer.** 10 FM is an internet radio station from Lithuania that plays music 24/7, with news, weather and a time check every hour from 7:00 to 22:00.

![10 FM](screenshot.png)

## Download

Get **`10FM.exe`** from **[Releases](../../releases/latest)** (Windows 10 and 11) and run it. No installation.

- If Windows says "Windows protected your PC", choose **More info → Run anyway** (the app is not code-signed).
- 10 FM uses the **Microsoft Edge WebView2 Runtime**, which Windows 10 / 11 almost always already has.

## What it does

- **Starts playing as soon as you open it**
- See what's playing now, what's up next and when the next news is
- Like or dislike songs, request a song, sleep timer, share
- **Keeps playing when you close the window** — the 10 FM icon stays next to the clock. Click it to open the window again; right-click for more
- **Media keys** on your keyboard: ⏯ play / pause
- **Start with Windows** (right-click the icon) — starts quietly next to the clock
- **Updates by itself** — checks once a day and, with one click, downloads the new version and restarts

## Mac, Linux, Android and iPhone

The same [release](../../releases/latest) also has 10 FM for other devices:

| Device | File |
|---|---|
| Mac | `10FM-x.y.z-mac-arm64.dmg` (Apple chip) or `-mac-x64.dmg` (Intel). First launch: right-click the app → Open |
| Linux | `10FM-x.y.z-linux-x64.AppImage` or `.deb` |
| Android | `10FM.apk` |
| iPhone | `10FM.ipa` (install with AltStore or Sideloadly) |

For radio, TV and Control Center in one phone app, see [10](https://github.com/Vakajank-cy/10-app).

## Changes

### 1.0.1
- Fixed: on some computers the window stayed white and stopped responding. The page now always fills the window and follows the screen scale.
- Starts playing as soon as you open the app (not when it starts quietly with Windows).
- Keeps a small log at `%LOCALAPPDATA%\10FM\10fm.log` to help with problems.

## About this repository

This repository only holds the ready-made app for download. The station itself and the app's source code are not public.

© 2026 Vakaris Jonas Jankauskas (Vakajank-cy). Free to download and use for listening; see [LICENSE](LICENSE).
