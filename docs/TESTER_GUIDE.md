# Tester Guide (YubNub Android)

*Deutsche Anleitung: [ANLEITUNG_DE.md](https://github.com/DerFeineOtter/YubNub/blob/main/docs/android/ANLEITUNG_DE.md)*

**Requirements:** Android 8.0 or newer, 64-bit ARM (ARM64), OpenGL ES 3.0, about 6 GB of free storage, and your own unpacked game files. There is no APK to download: you build the app from your own `main.dol`.

## Setup

1. Build the app, either [in Google Colab](https://colab.research.google.com/github/DerFeineOtter/YubNub/blob/main/tools/colab/build_android_colab.ipynb) with just your phone or on a Windows PC by dropping `main.dol` onto `tools\pc_builder\build_yubnub.bat`. Then install `app-release.apk` and launch **YubNub**. Google Play Protect may say it hasn't seen this app before. **Scan app** sends the APK to Google for a check first. To install without that, tap **More details**, then **Install without scanning**.
2. Tap **"Allow Access"** (*Zugriff erlauben*), enable YubNub in the list, and return to the app. It will automatically create the `YubNub` folder in your internal storage.
3. Copy your unpacked game files into `Internal Storage/YubNub/game/` (via USB from a PC or using a file manager). Afterward, these entries must exist:
   - `YubNub/game/sys/main.dol`
   - `YubNub/game/files/` containing all disc files
4. Tap **"Check Again"** (*Erneut prüfen*). If everything matches, the start page appears. Tap **"Play"** (*Spielen*). Otherwise, the app will display the reason (for example, a mismatched `main.dol` version).

### Updating from Earlier Builds

The app tells you when there is a new version and opens the project page. It downloads and installs nothing. Build the new version the same way as the first one.

An app can only be installed over one with the same signature. A PC always uses the same one; from Colab, keep `yubnub-signatur.keystore` and select it together with `main.dol` next time. If Android refuses, uninstall the old app once — your `YubNub/` folder, game files, and saves remain intact.

## Controls

The default is a modern **mobile shooter touch layout** (`preset = "shooter"`):

| Control | Function |
|---|---|
| Dynamic left joystick | Floating movement stick that spawns wherever your left thumb touches |
| Static crosshair + drag-to-aim | Centered reticle in `SHOOTER` mode; swipe the right half to aim |
| `FIRE` + drag-to-aim | Fire button that lets you keep aiming smoothly while holding `FIRE` |
| Labeled buttons | Action buttons labeled for quick recognition (e.g. `A`, `B`, `C`, `Z`, `+`, `−`, `A+B`, `SHAKE`) |
| `MENU` / `AIM` | Shows the current mode and switches between Menu mode (tap to click, drag pointer) and Shooter mode |
| `CFG` | Opens the in-game settings: preset, sensitivity, gyro, button size, opacity and edge distance on the first page, graphics and sound on the second |
| `SHOT`, `LOG` (top right) | Takes a screenshot; shares a diagnostic report |
| Back gesture or button | Minus (−) button |

To switch back to the original 1:1 Wii Remote layout, set `preset = "classic"` under `[touch]` in `YubNub/config.toml`. For 4-finger play, select the **`CLAW`** preset (`preset = "claw"` or inside `CFG`). Optional gyro aiming can be set to `off`, `ads`, or `always`, and `edge_inset` adjusts the margin from screen edges/camera cutouts — tap **`SAVE`** in the `CFG` panel to persist all changes directly to `config.toml`.

A Bluetooth or USB gamepad works out of the box with no setup required. Touch controls hide automatically as soon as you use a gamepad, and tapping the screen brings them back. Press **L3 + R3** to toggle between Menu and Shooter mode. To close the game, swipe it away from Android's Recent Apps screen.

## Audio & Display Settings

Change these on the app's start page or in the game under **CFG › GRAPHICS**; what is marked with `*` needs a restart. They live in `YubNub/config.toml` (delete the file to reset to defaults):

- **Resolution (`resolution_scale`):** `1` is the original 640x448, `2` and `3` are sharper and need a faster GPU. The start page also offers `4`.
- **Frame rate (`show_fps`):** Small counter in a corner of the picture.
- **Audio (`[audio]`):** Wii audio via native **AAudio** is now included. Adjust `enabled = true/false` and `volume = 1.0` under `[audio]`. Bluetooth headphones are supported and reconnect automatically when connecting or disconnecting during gameplay.
- **Aspect ratio (`[display]`):** Set `aspect_ratio` to `"4:3"` (default), `"16:9"` (real widescreen, shows more of the scene) or `"auto"` (whichever fills your screen better). Restart the game afterward.

## Reporting Bugs

If you spot a graphical glitch or audio issue, tap **SHOT** first, then tap **LOG** and send over the generated ZIP file. After a crash, relaunch YubNub and the app will offer to **"Share Last Crash Report"** (*Letzten Crash-Report teilen*).

All reports are also saved under `YubNub/logs/yubnub_report_<date>_<time>.zip`. They contain the last session's log, crash details, session screenshots, and device info (model, Android version, GPU driver), but no game files or save data.

## Known Issues

- After 5 minutes without input, the virtual Wii Remote disconnects and the game pauses; press any button to reconnect it.
- After reinstalling the app, it may offer to share an older crash report again if `last_crash.log` is still in the `YubNub/logs/` folder.
