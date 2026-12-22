# YubNub Android — Quick Setup Guide (No PC Needed)

*Deutsche Anleitung: [ANLEITUNG_DE.md](https://github.com/DerFeineOtter/YubNub/blob/main/docs/android/ANLEITUNG_DE.md)*

**Requirements:** Android 8.0 or newer, 64-bit ARM (ARM64), OpenGL ES 3.0, about 6 GB of free storage, and your own unpacked game files (`DATA/sys/main.dol` and `DATA/files/`).

## 1. Install & Copy Game Files

1. Open the [Colab notebook](https://colab.research.google.com/github/DerFeineOtter/YubNub/blob/main/tools/colab/build_android_colab.ipynb), run its five cells in order and select your `main.dol` when asked. The build takes roughly 30 to 60 minutes. Tap the downloaded `app-release.apk` to install it (allow **"Install unknown apps"** if prompted). Google Play Protect may say it hasn't seen this app before. **Scan app** sends the APK to Google for a check first. To install without that, tap **More details**, then **Install without scanning**.
2. Open **YubNub**, tap **"Allow Access"** (*Zugriff erlauben*), enable YubNub in the list, and return to the app. This creates the `YubNub` folder in your internal storage.
3. Open your file manager and copy the contents of your game's `DATA` folder directly into `Internal Storage/YubNub/game/`. You do **not** need the `UPDATE` folder. Afterward, the structure must look like this:
   * `Internal Storage/YubNub/game/sys/main.dol`
   * `Internal Storage/YubNub/game/files/` (all disc files inside)
4. Go back to **YubNub** and tap **"Check Again"** (*Erneut prüfen*). If everything is in the right place, the start page appears. Tap **"Play"** (*Spielen*).

*Updating:* The app tells you about new versions but installs nothing. Run the notebook again, and select `yubnub-signatur.keystore` from last time together with `main.dol`. Without it, uninstall the old app first — your `YubNub/` folder and save files remain intact.

## 2. Basic Controls

* **Dynamic Joystick & Static Crosshair:** Move with the floating left stick and aim on the right half of the screen in `SHOOTER` mode.
* **`FIRE` + Drag-to-Aim:** Hold `FIRE` and drag with the same thumb to track targets smoothly.
* **Labeled Buttons:** Clearly labeled Wii actions (use **A+B** on the title screen).
* **`MENU` / `AIM`:** Shows the current mode. Tap it to switch between Menu mode (tap to click, drag pointer) and Shooter mode.
* **`CFG`:** Opens the in-game settings to resize touch controls, adjust `edge_inset`, toggle gyro aiming (`off` / `ads` / `always`), switch presets (`SHOOTER` / `CLAW` / `CLASSIC`), and tap **`SAVE`** to keep changes in `config.toml`.
* **Presets & Fallback:** Set `preset = "claw"` for a 4-finger layout or `preset = "classic"` for the original 1:1 Wii layout under `[touch]` in `Internal Storage/YubNub/config.toml`.
* **Gamepad:** Bluetooth or USB controllers work automatically; touch controls hide when a button is pressed and return on screen tap.

## 3. Graphics & Audio

Use the app's start page or **CFG › GRAPHICS** in the game (`*` needs a restart). The same values are in `config.toml`:

* **Resolution:** `resolution_scale` from `1` (original) to `4` under `[display]`. Try `2` first.
* **Frame counter:** `show_fps = true` under `[display]`.
* **Audio (AAudio):** Wii audio is now built in. Configure `enabled` and `volume` under `[audio]` in `config.toml`; Bluetooth headphones are supported and re-route automatically when connected or disconnected.
* **Widescreen:** Set `aspect_ratio` to `"4:3"`, `"16:9"` or `"auto"` under `[display]` in `config.toml`.

## 4. How to Report Bugs & Crashes

* **Visual glitches, stutters, or audio issues:** Tap **SHOT** (top right) to capture the issue, then tap **LOG** and send the generated `.zip` file.
* **After a crash:** Reopen **YubNub** and tap **"Share Last Crash Report"** (*Letzten Crash-Report teilen*).
* All reports are also saved in `Internal Storage/YubNub/logs/`. They only contain logs, screenshots, and device info — no game files or saves.

*(To reset settings, simply delete `Internal Storage/YubNub/config.toml`.)*
