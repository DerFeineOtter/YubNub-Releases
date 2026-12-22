# Tester Guide (YubNub Android)

**Requirements:** Android 8.0 or newer, 64-bit ARM (ARM64), OpenGL ES 3.0, about 6 GB of free storage, and your own unpacked game files. The APK does not include any game assets.

## Setup

1. Install the APK and launch **YubNub**. Google Play Protect may say it hasn't seen this app before. **Scan app** sends the APK to Google for a check first. To install without that, tap **More details**, then **Install without scanning**.
2. Tap **"Allow Access"** (*Zugriff erlauben*), enable YubNub in the list, and return to the app. It will automatically create the `YubNub` folder in your internal storage.
3. Copy your unpacked game files into `Internal Storage/YubNub/game/` (via USB from a PC or using a file manager). Afterward, these entries must exist:
   - `YubNub/game/sys/main.dol`
   - `YubNub/game/files/` containing all disc files
4. Tap **"Check Again"** (*Erneut prüfen*). If everything matches, the game launches automatically; otherwise, the app will display the reason (for example, a mismatched `main.dol` version).

### Updating from Earlier Builds

The app offers new versions by itself. Tap **Update**, then confirm in the Android installer. The Play Protect question can appear again; the update is not installed until you answer it.

Starting with the first release-signed APK, future updates can be installed directly over the existing app without losing data. When switching from an older debug-signed Alpha build, uninstall the old app once first — your `YubNub/` folder, game files, and saves remain intact.

## Controls

Alpha 3 introduces a modern **mobile shooter touch layout** (`preset = "shooter"` by default):

| Control | Function |
|---|---|
| Dynamic left joystick | Floating movement stick that spawns wherever your left thumb touches |
| Static crosshair + drag-to-aim | Centered reticle in `SHOOTER` mode; swipe the right half to aim |
| `FIRE` + drag-to-aim | Fire button that lets you keep aiming smoothly while holding `FIRE` |
| Labeled buttons | Action buttons labeled for quick recognition (e.g. `A`, `B`, `C`, `Z`, `+`, `−`, `A+B`, `SHAKE`) |
| `MENU` / `AIM` | Shows the current mode and switches between Menu mode (tap to click, drag pointer) and Shooter mode |
| `CFG` | Opens the in-game touch layout tuner: preset, sensitivity, gyro, button size, opacity and edge distance |
| `SHOT`, `LOG` (top right) | Takes a screenshot; shares a diagnostic report |
| Back gesture or button | Minus (−) button |

To switch back to the original 1:1 Wii Remote layout, set `preset = "classic"` under `[touch]` in `YubNub/config.toml`. For 4-finger play, select the **`CLAW`** preset (`preset = "claw"` or inside `CFG`). Optional gyro aiming can be set to `off`, `ads`, or `always`, and `edge_inset` adjusts the margin from screen edges/camera cutouts — tap **`SAVE`** in the `CFG` panel to persist all changes directly to `config.toml`.

A Bluetooth or USB gamepad works out of the box with no setup required. Touch controls hide automatically as soon as you use a gamepad, and tapping the screen brings them back. Press **L3 + R3** to toggle between Menu and Shooter mode. To close the game, swipe it away from Android's Recent Apps screen.

## Audio & Display Settings

All settings live in `YubNub/config.toml` (delete the file to reset to defaults):

- **Audio (`[audio]`):** Wii audio via native **AAudio** is now included. Adjust `enabled = true/false` and `volume = 1.0` under `[audio]`. Bluetooth headphones are supported and reconnect automatically when connecting or disconnecting during gameplay.
- **Aspect ratio (`[display]`):** Set `aspect_ratio` to `"4:3"` (default), `"16:9"` (real widescreen, shows more of the scene) or `"auto"` (whichever fills your screen better). Restart the game afterward.

## Reporting Bugs

If you spot a graphical glitch or audio issue, tap **SHOT** first, then tap **LOG** and send over the generated ZIP file. After a crash, relaunch YubNub and the app will offer to **"Share Last Crash Report"** (*Letzten Crash-Report teilen*).

All reports are also saved under `YubNub/logs/yubnub_report_<date>_<time>.zip`. They contain the last session's log, crash details, session screenshots, and device info (model, Android version, GPU driver), but no game files or save data.

## Known Issues

- One character's cape in the first cutscene is heavily distorted (existing issue across all platforms).
- After 5 minutes without input, the virtual Wii Remote disconnects and the game pauses; press any button to reconnect it.
- After reinstalling the app, it may offer to share an older crash report again if `last_crash.log` is still in the `YubNub/logs/` folder.
