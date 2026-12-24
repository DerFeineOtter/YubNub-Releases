<p align="center">
  <img src="assets/banner.svg" width="100%" alt="YubNub, Episode Beta II: Hyperdrive Overhaul. View from a cockpit at the jump to lightspeed; the instruments show 60 FPS, measured on a PC.">
</p>

<p align="center">
  <a href="https://colab.research.google.com/github/DerFeineOtter/YubNub-Releases/blob/main/build_android_colab.ipynb"><b>📱 Build it on your phone</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/DerFeineOtter/YubNub-Releases/releases/latest"><b>💻 Builder for PC</b></a>
  &nbsp;·&nbsp;
  <a href="docs/android/GUIDE_EN.md"><b>📖 Guide</b></a>
  &nbsp;·&nbsp;
  <a href="docs/android/ANLEITUNG_DE.md"><b>📖 Anleitung auf Deutsch</b></a>
  &nbsp;·&nbsp;
  <a href="RELEASE_NOTES.md">Release notes</a>
</p>

YubNub is a fan project that brings a classic Wii shooter to Android as a native app. This page has the builder, the guides and the version information the app reads. The builder in the [latest release](https://github.com/DerFeineOtter/YubNub-Releases/releases/latest), **Beta 0.0.2 “Hyperdrive Overhaul”**, contains the full source code.

**There is no app to download.** A finished app would contain translated game code, and that isn't ours to share. You build it yourself from your own unpacked game files. They are not included here, and we can't help you find them.

<img src="assets/saber-blue.svg" width="100%" alt="">

## Before you start

| | You need |
|---|---|
| **Phone** | Android 8.0 or newer, 64-bit ARM, OpenGL ES 3.0 |
| **Storage** | About 6 GB free |
| **Game files** | Your own unpacked copy, version r2.91120a: a folder `DATA` with `sys/` and `files/` |

This is a beta. Expect glitches, and please report them. The app and the guides are in German and English. The Windows builder and the buttons of the notebook are in German for now.

## Build the app

Pick one way. All of them use your own `main.dol` from `DATA/sys/`. The [guide](docs/android/GUIDE_EN.md) explains every step.

**On your phone, with Google Colab** (free, needs a Google account, no GitHub account)

1. Open the [notebook](https://colab.research.google.com/github/DerFeineOtter/YubNub-Releases/blob/main/build_android_colab.ipynb) and run its five cells in order with ▶.
2. Select your `main.dol` when cell 3 asks for it.
3. After roughly 30 to 60 minutes your browser downloads `app-release.apk`. Keep the second file, `yubnub-signatur.keystore`, for the next build.

**On a Windows PC**

1. Download `YubNub-Builder-…-windows.zip` from the [latest release](https://github.com/DerFeineOtter/YubNub-Releases/releases/latest) and unpack it.
2. Drop your `main.dol` onto `tools\pc_builder\build_yubnub.bat`. It tells you which tools are missing.
3. Choose the Android app, the Windows version or both. The result is in the folder `out`.

**On Linux or macOS**

1. Download `YubNub-Builder-…-linux-macos.tar.gz` from the [latest release](https://github.com/DerFeineOtter/YubNub-Releases/releases/latest) and unpack it.
2. Run `tools/pc_builder/build_yubnub.sh --dol /path/to/main.dol`. With `--dry-run` it only shows what is missing.
3. The app is in `out/android/`.

Please don't pass on the app you built.

## Install on your phone

1. Open `app-release.apk`. If Android asks, allow installing unknown apps. If Google Play Protect stops you, see [Questions](#questions).
2. Open **YubNub**, tap **Allow access**, switch YubNub on in the list and go back.
3. Under **Import game files**, pick your folder `DATA`, or a ZIP file of it. These are more than 60,000 small files, so it takes a few minutes. Keep the app open meanwhile.
4. Once it says **Game files ready**, tap **PLAY**. On the title screen a single tap is enough.

You can also copy the contents of `DATA` to `YubNub/game/` yourself. Always take the whole folder `sys`: its file `fst.bin` lets the app notice when files are missing.

<img src="assets/saber-green.svg" width="100%" alt="">

## Controls

The **MENU** / **AIM** button switches between two modes and shows the current one. In **MENU** you tap to select and drag to move the pointer. **AIM** is for playing:

| Control | What it does |
|---|---|
| Left half of the screen | Move. The joystick appears where your thumb lands. |
| Right half of the screen | Aim by dragging. The figure turns with your thumb. |
| **FIRE** | Shoot. Keep your thumb down and drag to aim at the same time. |
| **ADS** | Zoom in while held. |
| **HERO** | Open an offered hero, press again to accept. |
| **SEAT** / **ITEM** | Change the seat in a vehicle / switch grenade, gadget or Force power. |
| **CFG** | Change the controls, on the second page graphics and sound, on the third flying. **SAVE** keeps the changes. |
| **SHOT** / **LOG** | Take a screenshot / share a bug report. |

There are three layouts, which you can pick in **CFG**:

- **SHOOTER:** the default, for two thumbs
- **CLAW:** for four fingers
- **CLASSIC:** the original Wii Remote buttons

**In a starship** the buttons change by themselves: the left stick sets the speed and rolls, the right one turns the ship, and there are buttons to shoot, lock on, fire a missile, evade, land and bail out.

**First person:** switch `VIEW` under **CFG › GRAPHICS**.

Bluetooth and USB gamepads work without setup. The layout is that of current shooters and switches between menu and battle by itself. D-pad up orders fighters nearby to follow or hold.

## Settings

Change these in the app, the profile on the **Bridge** and the rest under **Settings**, or in the game under **CFG › GRAPHICS**. There, a `*` marks what needs a restart.

| Setting | What it does |
|---|---|
| Graphics profile | **Performance**, **Balanced** or **Quality**. The best place to start. |
| Resolution | `1x` is the original, higher values are sharper and need a faster phone. It can drop by itself when needed. |
| Frame rate limit | 30 keeps the phone cooler, and the game runs at the same speed. |
| Show FPS | A small counter in a corner of the picture |
| Aspect ratio | `4:3`, `16:9`, `21:9`, exactly your screen or automatic |
| Field of view | How much of your surroundings you see |
| Cinematic lighting | Stronger colors and deeper shadows, in two strengths or off |
| Volume, latency | Effects, speech and music have their own volume. Raise the latency if the sound crackles. |
| Battles | Bots on Easy, Normal or Hard, their number per team, and how long a battle lasts. Fewer bots help weak phones most. |
| Fixes for the game | Mistakes of the prototype that YubNub repairs. Each can be switched off. |

All values are also in `YubNub/config.toml`. If you delete the file, the app creates a new one with the defaults.

## Mods

Mods are optional. The app reads them straight from their ZIP file, and your game files stay unchanged: HD textures, sounds, videos and interface. The [modding guide](docs/modding/MODDING_GUIDE_EN.md) ([Deutsch](docs/modding/MODDING_GUIDE_DE.md)) shows how to install them and make your own. None are included here.

## Updates

The app checks this page at most every six hours and tells you when there is a new version. It downloads and installs nothing: you build the new version the same way as the first one. Your game files, settings and saves stay in place.

<img src="assets/saber-red.svg" width="100%" alt="">

## Found a bug?

1. Tap **SHOT** when you see it.
2. Tap **LOG** and send us the ZIP file.
3. After a crash, open the app again and choose **Share the last crash report**.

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
