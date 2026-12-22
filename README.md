<p align="center">
  <img src="assets/banner.svg" width="100%" alt="YubNub Android test builds. Episode Alpha III: The Sound Awakens.">
</p>

<p align="center">
  <a href="https://github.com/DerFeineOtter/YubNub-Releases/releases/download/v0.1.0-android-alpha3/app-release.apk"><b>⬇ Download the APK (Alpha 3)</b></a>
  &nbsp;·&nbsp;
  <a href="RELEASE_NOTES.md">Release notes</a>
  &nbsp;·&nbsp;
  <a href="docs/TESTER_GUIDE_NO_PC.md">Quick setup</a>
  &nbsp;·&nbsp;
  <a href="docs/TESTER_GUIDE.md">Full guide</a>
</p>

YubNub is a fan project that brings a classic Wii shooter to Android as a native app. This repository holds the test builds, the guides and the update information the app reads.

**You need your own unpacked game files.** They are not included here or in the app, and we can't help you find them.

<img src="assets/saber-blue.svg" width="100%" alt="">

## Before you start

| | You need |
|---|---|
| **Phone** | Android 8.0 or newer, 64-bit ARM, OpenGL ES 3.0 |
| **Storage** | About 6 GB free |
| **Game files** | Your own unpacked copy with `DATA/sys/main.dol` and `DATA/files/` |

This is an alpha. Expect glitches, and please report them. The app's own setup screens are in German for now, so this page lists the German labels too.

## Install on your phone

1. Download [`app-release.apk`](https://github.com/DerFeineOtter/YubNub-Releases/releases/download/v0.1.0-android-alpha3/app-release.apk) and open it. If Android asks, allow installing unknown apps. If Google Play Protect stops you, see [Questions](#questions).
2. Open **YubNub**, tap **Allow Access** (*Zugriff erlauben*), enable YubNub in the list and go back. The app creates a `YubNub` folder in your internal storage.
3. With a file manager, copy the contents of your `DATA` folder into `YubNub/game/`:

   ```text
   Internal Storage/
   └── YubNub/
       └── game/
           ├── sys/main.dol
           └── files/
   ```
4. Tap **Check Again** (*Erneut prüfen*). If everything is in place, the game starts.
5. On the title screen, tap **A+B**.

<details>
<summary><b>Install from a Windows PC instead</b></summary>

<br>

The installer copies the app and the game files over USB. Put these into one folder:

- `app-release.apk`, `install_yubnub.bat` and `install_yubnub.ps1` from the [release page](https://github.com/DerFeineOtter/YubNub-Releases/releases)
- Google's [`platform-tools`](https://developer.android.com/tools/releases/platform-tools) folder, unzipped
- your `DATA` folder

Then turn on USB debugging on the phone, connect it and double-click `install_yubnub.bat`. The installer replaces any game files already in `YubNub/game/`; saves are not touched.

</details>

<img src="assets/saber-green.svg" width="100%" alt="">

## Controls

The **MENU** / **AIM** button switches between two modes and shows the current one. In **MENU** you tap to select and drag to move the pointer. **AIM** is for playing:

| Control | What it does |
|---|---|
| Left half of the screen | Move. The joystick appears where your thumb lands. |
| Right half of the screen | Aim by dragging. |
| **FIRE** | Shoot. Keep your thumb down and drag to aim at the same time. |
| **ADS** | Zoom in while held. |
| **CFG** | Change the layout, button size, sensitivity and gyro aiming. **SAVE** keeps the changes. |
| **SHOT** / **LOG** | Take a screenshot / share a bug report. |

There are three layouts, which you can pick in **CFG**:

- **SHOOTER:** the default, for two thumbs
- **CLAW:** for four fingers
- **CLASSIC:** the original Wii Remote buttons

Bluetooth and USB gamepads work without setup. Press **L3 + R3** to switch between the two modes.

## Settings

Everything else is in `YubNub/config.toml`. Restart the game after a change. If you delete the file, the app creates a new one with the defaults.

| Setting | Values | Section |
|---|---|---|
| `aspect_ratio` | `"4:3"`, `"16:9"` or `"auto"` | `[display]` |
| `volume` | `0.0` to `1.0` | `[audio]` |
| `latency_ms` | Raise it if the sound crackles (default `40`) | `[audio]` |
| `preset` | `"shooter"`, `"claw"` or `"classic"` | `[touch]` |
| `gyro_mode` | `"off"`, `"ads"` or `"always"` | `[touch]` |

## Updates

From Alpha 3 on, the app looks for updates by itself and offers to install them. It checks this repository at most every six hours and verifies each download before installing. Your game files, settings and saves stay in place.

<img src="assets/saber-red.svg" width="100%" alt="">

## Found a bug?

1. Tap **SHOT** when you see it.
2. Tap **LOG** and send us the ZIP file.
3. After a crash, open the app again and choose **Share Last Crash Report** (*Letzten Crash-Report teilen*).

A report contains the log, your screenshots and device information (model, Android version, graphics driver). It contains no game files and no saves. If you attach it to a public [issue](https://github.com/DerFeineOtter/YubNub-Releases/issues), anyone can download it.

## Questions

<details><summary><b>Google Play Protect says "App scan recommended".</b></summary><br>Play Protect asks this about apps it hasn't seen before, on the first install and sometimes on updates. <b>Scan app</b> sends the APK to Google for a check first. To install without that, tap <b>More details</b>, then <b>Install without scanning</b>. Nothing is installed until you answer.</details>

<details><summary><b>The app says my files don't match.</b></summary><br>YubNub works with one specific version of the game. The message on the screen tells you what is wrong: missing files, or a <code>main.dol</code> from another version.</details>

<details><summary><b>Android refuses to install the update.</b></summary><br>That happens when a build was signed with a different key. Uninstall YubNub once and install the new APK. The <code>YubNub</code> folder with your game files and saves stays on the phone.</details>

<details><summary><b>The game pauses by itself.</b></summary><br>After five minutes without input the virtual Wii Remote switches off. Press any button to continue.</details>

<details><summary><b>How do I close the game?</b></summary><br>Swipe it away from the recent apps screen.</details>

---

<sub>YubNub is an unofficial, non-commercial fan project. It is not affiliated with, endorsed by or sponsored by Lucasfilm Ltd., The Walt Disney Company, Nintendo or any other rights holder. Star Wars and related names are trademarks of Lucasfilm Ltd. All artwork in this repository was made for this project.</sub>
