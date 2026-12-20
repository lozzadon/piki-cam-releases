# Piki Cam Releases

Public release binaries and update feed for **Piki Cam** (Linux Desktop & Android).

## Linux Desktop (ChromeOS Crostini / Debian 12+ / Ubuntu 22.04+)

Download `piki-cam_1.1.0_amd64.deb` from the [Latest Release](https://github.com/lozzadon/piki-cam-releases/releases/latest) and install:

```bash
sudo apt update
sudo apt install ./piki-cam_1.1.0_amd64.deb
```

Launch **Piki Cam** from your app launcher or run `piki-cam` in a terminal.

### ChromeOS Linux (Crostini) Tips
- **Webcam access:** Share your webcam into Linux under **ChromeOS Settings → Developers → Linux development environment → Manage USB devices**, then click **Retry** in the viewfinder.
- **Older Intel GPUs (e.g., ThinkPad T420 / HD 3000):** If VirGL OpenGL rendering ever lags, launch in CPU software mode via `piki-cam --software` (or right-click the Piki Cam app icon → **Launch in Software Mode (CPU)**).
- **Exports & data:** Photos/stickers save to `~/Pictures/PikiCam`; app data lives in `~/.local/share/pikicam` and `~/.config/pikicam`.

### Keyboard Shortcuts (Linux)
- `Space` / `Enter` — Snap photo (when camera is open)
- `Esc` — Close topmost sheet / camera / selection
- `G` — Cycle screen fill-flash (`OFF` → `ON` → `AUTO`)
- `F` — Flip webcam (when 2+ cameras are connected)
- `D` — Toggle Darkroom (when prints are developing)
- `Ctrl+,` — Open/close Settings
- **Mouse wheel:** Scroll up at the top of the gallery to pull open the camera; scroll over the viewfinder or zoom wheel to zoom (`1.0×–4.0×`).

## Android (Android 8.0+ / One UI 2+)

Download `PikiCam-v1.1.0-debug.apk` from the [Latest Release](https://github.com/lozzadon/piki-cam-releases/releases/latest) and install on your Android phone or Galaxy Tab.

## In-App Update Feed

Apps can query the latest release metadata publicly without authentication:

```
https://api.github.com/repos/lozzadon/piki-cam-releases/releases/latest
```
