<p align="center">
  <img src="assets/banner.svg" width="100%" alt="YubNub for Android, build it yourself. Episode Alpha IV: A New Build.">
</p>

<p align="center">
  <a href="https://colab.research.google.com/github/DerFeineOtter/YubNub/blob/main/tools/colab/build_android_colab.ipynb"><b>📱 Build it on your phone</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/DerFeineOtter/YubNub/tree/main/tools/pc_builder"><b>💻 Build it on a PC</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/DerFeineOtter/YubNub/blob/main/docs/android/ANLEITUNG_DE.md"><b>📖 Anleitung auf Deutsch</b></a>
  &nbsp;·&nbsp;
  <a href="RELEASE_NOTES.md">Release notes</a>
</p>

YubNub is a fan project that brings a classic Wii shooter to Android as a native app. This page has the guides and the version information the app reads. The source code is in [DerFeineOtter/YubNub](https://github.com/DerFeineOtter/YubNub).

**There is no app to download.** A finished app would contain translated game code, and that isn't ours to share. You build it yourself from your own unpacked game files. They are not included here, and we can't help you find them.

<img src="assets/saber-blue.svg" width="100%" alt="">

## Before you start

| | You need |
|---|---|
| **Phone** | Android 8.0 or newer, 64-bit ARM, OpenGL ES 3.0 |
| **Storage** | About 6 GB free |
| **Game files** | Your own unpacked copy with `DATA/sys/main.dol` and `DATA/files/` |

This is an alpha. Expect glitches, and please report them. The app's own setup screens are in German for now, so this page lists the German labels too.

## Build the app

Pick one way. Both use your own `main.dol` from `DATA/sys/`. If a link shows a 404 page, the source repository isn't public yet.

**On your phone, with Google Colab** (free, needs a Google account)

1. Open the [notebook](https://colab.research.google.com/github/DerFeineOtter/YubNub/blob/main/tools/colab/build_android_colab.ipynb) and run its five cells in order with ▶.
2. Select your `main.dol` when cell 3 asks for it.
3. After roughly 30 to 60 minutes your browser downloads `app-release.apk`. Keep the second file, `yubnub-signatur.keystore`, for the next build.

**On a Windows PC**

1. [Download the source code](https://github.com/DerFeineOtter/YubNub/archive/refs/heads/main.zip) and unpack it.
2. Drop your `main.dol` onto `tools\pc_builder\build_yubnub.bat`. It tells you which tools are missing.
3. Choose the Android app, the Windows version or both. The result is in the folder `out`.

Please don't pass on the app you built.

## Install on your phone

1. Open `app-release.apk`. If Android asks, allow installing unknown apps. If Google Play Protect stops you, see [Questions](#questions).
2. Open **YubNub**, tap **Allow Access** (*Zugriff erlauben*), enable YubNub in the list and go back. The app creates a `YubNub` folder in your internal storage.
3. With a file manager, copy the contents of your `DATA` folder into `YubNub/game/`:

   ```text
   Internal Storage/
   └── YubNub/
       └── game/
           ├── sys/main.dol
           └── files/
   ```
4. Tap **Check Again** (*Erneut prüfen*), then **Play** (*Spielen*).
5. On the title screen, tap **A+B**.

<img src="assets/saber-green.svg" width="100%" alt="">

## Controls

The **MENU** / **AIM** button switches between two modes and shows the current one. In **MENU** you tap to select and drag to move the pointer. **AIM** is for playing:

| Control | What it does |
|---|---|
| Left half of the screen | Move. The joystick appears where your thumb lands. |
| Right half of the screen | Aim by dragging. |
| **FIRE** | Shoot. Keep your thumb down and drag to aim at the same time. |
| **ADS** | Zoom in while held. |
| **CFG** | Change the controls, and on the second page graphics and sound. **SAVE** keeps the changes. |
| **SHOT** / **LOG** | Take a screenshot / share a bug report. |

There are three layouts, which you can pick in **CFG**:

- **SHOOTER:** the default, for two thumbs
- **CLAW:** for four fingers
- **CLASSIC:** the original Wii Remote buttons

Bluetooth and USB gamepads work without setup. Press **L3 + R3** to switch between the two modes.

## Settings

Change these on the app's start page, or in the game under **CFG › GRAPHICS**. There, a `*` marks what needs a restart.

| Setting | What it does |
|---|---|
| Resolution | `1x` is the original, `2x` and `3x` are sharper and need a faster phone. |
| Show FPS | A small counter in a corner of the picture |
| Aspect ratio | `4:3`, `16:9` or automatic |
| Volume, latency | Raise the latency if the sound crackles. |

All values are also in `YubNub/config.toml`. If you delete the file, the app creates a new one with the defaults.

## Updates

The app checks this page at most every six hours and tells you when there is a new version. It downloads and installs nothing: you build the new version the same way as the first one. Your game files, settings and saves stay in place.

<img src="assets/saber-red.svg" width="100%" alt="">

## Found a bug?

1. Tap **SHOT** when you see it.
2. Tap **LOG** and send us the ZIP file.
3. After a crash, open the app again and choose **Share Last Crash Report** (*Letzten Crash-Report teilen*).

A report contains the log, your screenshots and device information (model, Android version, graphics driver). It contains no game files and no saves. If you attach it to a public [issue](https://github.com/DerFeineOtter/YubNub-Releases/issues), anyone can download it.

## Questions

<details><summary><b>Google Play Protect says "App scan recommended".</b></summary><br>Play Protect asks this about apps it hasn't seen before, and it has never seen the one you just built. <b>Scan app</b> sends the APK to Google for a check first. To install without that, tap <b>More details</b>, then <b>Install without scanning</b>. Nothing is installed until you answer.</details>

<details><summary><b>Where did the ready-made APK go?</b></summary><br>It was removed. It contained translated game code, so everyone now builds their own copy.</details>

<details><summary><b>The app says my files don't match.</b></summary><br>YubNub works with one specific version of the game. The message on the screen tells you what is wrong: missing files, or a <code>main.dol</code> from another version.</details>

<details><summary><b>Android refuses to install the new version.</b></summary><br>That happens when it was signed with a different key. In Colab, select <code>yubnub-signatur.keystore</code> from your last build together with <code>main.dol</code>. Or uninstall YubNub once and install the new app. The <code>YubNub</code> folder with your game files and saves stays on the phone.</details>

<details><summary><b>The game pauses by itself.</b></summary><br>After five minutes without input the virtual Wii Remote switches off. Press any button to continue.</details>

<details><summary><b>How do I close the game?</b></summary><br>Swipe it away from the recent apps screen.</details>

---

<sub>YubNub is an unofficial, non-commercial fan project. It is not affiliated with, endorsed by or sponsored by Lucasfilm Ltd., The Walt Disney Company, Nintendo or any other rights holder. Star Wars and related names are trademarks of Lucasfilm Ltd. All artwork in this repository was made for this project.</sub>
