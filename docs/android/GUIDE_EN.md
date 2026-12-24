# YubNub on Your Android Phone: Guide

*As of Beta 0.0.2 · [Deutsche Anleitung](ANLEITUNG_DE.md)*

YubNub brings a classic Wii shooter to your phone as an app of its own. This guide takes you from the first click into the game. You need no prior knowledge.

**Contents**

1. [Why is there no finished app?](#1-why-is-there-no-finished-app)
2. [What you need](#2-what-you-need)
3. [Way A: build with just your phone](#3-way-a-build-with-just-your-phone)
4. [Way B: build on a Windows PC](#4-way-b-build-on-a-windows-pc)
5. [Way C: build on Linux or macOS](#5-way-c-build-on-linux-or-macos)
6. [Install the app](#6-install-the-app)
7. [Import the game files and start](#7-import-the-game-files-and-start)
8. [The command bridge](#8-the-command-bridge)
9. [Controls](#9-controls)
10. [Graphics, sound and performance](#10-graphics-sound-and-performance)
11. [Mods](#11-mods)
12. [New versions](#12-new-versions)
13. [When something does not work](#13-when-something-does-not-work)

## 1. Why is there no finished app?

A finished app would contain the translated program code of the game, and that is not ours to give away. So we only publish our own source code. You build the app yourself, from your own game files.

That sounds harder than it is: you start the build, wait, and get a file called `app-release.apk`. Please do not pass it on.

## 2. What you need

| | |
|---|---|
| **Phone** | Android 8.0 or newer with a 64-bit ARM processor. That is true of almost every device since 2018. |
| **Storage** | about 6 GB free |
| **Game files** | your own extracted game, version **r2.91120a**: a folder `DATA` with `sys/main.dol` and `files/` |

The game files are not included, and we cannot help you find them. A disc image (`.iso`, `.wbfs`, `.rvz`) is not enough; it has to be extracted.

**Which way suits you?**

| | Way A: phone | Way B: Windows | Way C: Linux/macOS |
|---|---|---|---|
| You need | a browser and a Google account | a PC with about 25 GB of free space | a computer with about 25 GB of free space |
| You install | nothing | several developer programs | several developer programs |
| The build takes | roughly 30 to 60 minutes | about 5 to 30 minutes, depending on the PC | about 5 to 30 minutes, depending on the computer |
| You get | the app | the app, the game for Windows, or both | the app |

## 3. Way A: build with just your phone

A computer at Google does the work (“Google Colab”, free of charge). Of your game files, only the small file `main.dol` is uploaded, into your own session. Google deletes it together with the session. You do not need a GitHub account.

The buttons of the notebook are in German; the text next to them is in both languages.

1. Open the [notebook in Google Colab](https://colab.research.google.com/github/DerFeineOtter/YubNub-Releases/blob/main/build_android_colab.ipynb) and sign in with your Google account.
2. Tap ▶ at **cell 1**. Google warns that the notebook was not made by Google. Tap **Run anyway**.
3. Wait for the ✅, then start **cell 2**.
4. Start **cell 3**, tap **Choose files** and pick the `main.dol` from your folder `DATA/sys`. The notebook checks whether the version fits.
5. Start **cell 4** and then **cell 5**. The last one takes longest. Keep the screen on and the tab in front, or Google ends the session.
6. At the end the browser downloads two files. If it asks whether several downloads are allowed, agree:
   - `app-release.apk` is the app.
   - `yubnub-signatur.keystore` is your signature. **Keep it.** For the next build, pick it in cell 3 together with the `main.dol`, and the new app installs over the old one.

> **Tip:** Put the `main.dol` into a folder `YubNub` in your Google Drive and choose “Google Drive” in cell 3. Then you need not upload anything, and the app and the signature end up there as well.

Continue with [Install the app](#6-install-the-app).

## 4. Way B: build on a Windows PC

### Install the programs (only once)

Press the Windows key, type `powershell` and open **Windows PowerShell**. Paste these lines one after the other:

```powershell
winget install Kitware.CMake
winget install Ninja-build.Ninja
winget install LLVM.LLVM
winget install Microsoft.VisualStudio.2022.BuildTools --override "--passive --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
winget install EclipseAdoptium.Temurin.17.JDK
winget install Google.AndroidStudio
```

You can leave out the last two if you only want the Windows version.

Then start **Android Studio** once and follow its wizard. Open **More Actions › SDK Manager**, tick **Show Package Details** at the bottom right, and select exactly these versions:

| Tab | Entry |
|---|---|
| SDK Platforms | Android SDK Platform 37.0 |
| SDK Tools | Android SDK Build-Tools **36.0.0** |
| SDK Tools | NDK **30.0.16248370** |
| SDK Tools | CMake **4.4.5** |

### Build

1. Download `YubNub-Builder-…-windows.zip` from the [releases page](https://github.com/DerFeineOtter/YubNub-Releases/releases). Extract it to a short path such as `C:\YubNub`.
2. Open the folder `tools\pc_builder` in it.
3. Drag your `main.dol` onto the file **`build_yubnub.bat`**. The folder `DATA` works too.
4. Enter `1` for the Android app, `2` for Windows or `3` for both.

The script speaks German. It first checks whether everything is there; `[FEHLT]` marks what is missing, with the command to install it below. After installing something, open a new window and start again.

The result is in the folder `out`:

- **`out\android\app-release.apk`**: copy it to your phone, for example by USB cable into the folder `Download`.
- **`out\windows`**: put your folder `DATA` into it and start `setup_and_run.bat`.

<details>
<summary>Advanced: options</summary>

```powershell
# Only check, and show what would happen
powershell -ExecutionPolicy Bypass -File tools\pc_builder\build_yubnub.ps1 -DryRun

# Without questions, with at most four tasks at once (for PCs with little memory)
powershell -ExecutionPolicy Bypass -File tools\pc_builder\build_yubnub.ps1 -DolPath "D:\Game\DATA\sys\main.dol" -Target android -Jobs 4
```

</details>

## 5. Way C: build on Linux or macOS

Download `YubNub-Builder-…-linux-macos.tar.gz` from the [releases page](https://github.com/DerFeineOtter/YubNub-Releases/releases) and extract it. Then see what is still missing:

```bash
tools/pc_builder/build_yubnub.sh --dry-run
```

Next to each missing program stands the command to install it. You need CMake, Ninja, Clang, a JDK of version 17 or newer, and the Android SDK with the same versions as in [Way B](#4-way-b-build-on-a-windows-pc). Then build:

```bash
tools/pc_builder/build_yubnub.sh --dol /path/to/DATA/sys/main.dol
```

The app is then in `out/android/app-release.apk`. `--jobs 4` limits how many files are compiled at once. `--target desktop` also builds a program for the computer itself. On Linux and macOS it has **no window yet** and only helps developers to check things; the playable ones are the app and the Windows version.

## 6. Install the app

1. Tap `app-release.apk` on your phone, in the download notice or in your file manager.
2. Android says that apps from this source may not be installed. Tap **Settings**, switch **Allow from this source** on and go back.
3. Tap **Install**.
4. If **Google Play Protect** speaks up, Google does not know the app yet. That is normal, you have only just built it. **Scan app** sends it to Google for a check. To install without one, use **More details › Install without scanning**.

**Was YubNub installed before?** If Android refuses the new app, the old one has another signature. Uninstall it once and install the new one. The folder `YubNub` with game files, saves, mods and settings stays.

## 7. Import the game files and start

1. Open **YubNub** and tap **Allow access**. Switch YubNub on in the list and go back. The app now creates the folder `YubNub` in the internal storage.
2. Under **Import game files**, tap **Pick folder** and choose your folder `DATA`. If the game is on the phone as a `.zip`, use **Pick ZIP**. These are more than 60,000 small files, so it takes a few minutes. Keep the app open meanwhile.
3. Once it says **Game files ready** at the top, tap **PLAY**. On the title screen a single tap is enough.

You can also copy the contents of `DATA` yourself, for example by USB cable. It has to look like this:

```text
Internal storage/
└── YubNub/
    └── game/
        ├── sys/      (main.dol, fst.bin and others)
        └── files/
```

> **Important:** Always copy the whole folder `sys`. The file `fst.bin` in it lets the app notice when files got lost while copying. Missing files have been the most frequent cause of crashes so far.

## 8. The command bridge

The app opens with four areas:

| Area | What you find there |
|---|---|
| **Bridge** | Status, **PLAY**, graphics profile, import of the game files, backup and restore of saves, update check |
| **Mods** | Import mods, switch them on and off, change their order |
| **Settings** | Graphics, sound, mods, battles against bots and the fixes for the game |
| **Controls** | Pictures of the touch layouts, flying, gyro, zoom, vibration and the gamepad layout |

The music comes from your own game files. **♪** at the top right turns it off.

**Backing up saves:** **Back up** writes all saves into a `.zip` file of your choice. **Restore** replaces the current ones with those of the file; the former ones stay in the folder `YubNub/saves_before_restore/`.

## 9. Controls

There are two modes. The button at the upper edge shows the current one and switches between them:

- **MENU** for the menus: a tap selects, dragging moves the pointer.
- **AIM** for playing: move on the left, aim on the right.

| In AIM mode | |
|---|---|
| Left half of the screen | Move. The stick appears where your thumb lands. |
| Right half of the screen | Aim by dragging. The figure turns with your thumb, as in current shooters. |
| **FIRE** | Shoot. Leave the thumb there and drag to keep aiming. |
| **ADS** | Zoom while you hold it |
| **HERO** | Open an offered hero, press again to accept |
| **SEAT** | Change the seat in a vehicle |
| **ITEM** | Switch grenade, gadget or Force power |
| **SHOT** / **LOG** | Take a screenshot / share a report |

There are three layouts. The area **Controls** shows them as pictures:

- **SHOOTER**: the default, for two thumbs
- **CLAW**: for four fingers, with FIRE at the upper left
- **CLASSIC**: the buttons of the Wii Remote

### Flying

As soon as you sit in a starship, the buttons change by themselves:

| In a starship | |
|---|---|
| Left stick | up and down: speed, left and right: roll |
| Right stick | Turn the ship |
| **FIRE** (left and right) | Shoot |
| **LOCK** / **MISSILE** | Lock on / fire a missile |
| **EVADE** | Evasive maneuver |
| **LAND** / **EJECT** | Land / bail out in flight |

Under **Controls › Flying** you choose whether the two sticks apply to all vehicles or not at all, how sensitive the right one is, and whether pulling down raises the nose.

### Adjusting with CFG

Tap **CFG** in the game. The first page is about the controls: layout (`PRESET`), sensitivity (`SENS`), size and opacity of the buttons and their distance from the edge. You see changes at once. **SAVE** keeps them; without it they are gone when you quit. The upper right corner leads on to the pages `GRAPHICS` and `FLYING`.

**First person:** On the page `GRAPHICS`, `VIEW` switches between `3RD PERSON` and `1ST PERSON`.

**Aiming by tilting (gyro):** Set `GYRO` to `ADS` to aim by tilting the phone while you zoom. `ALWAYS` is always on, `OFF` turns it off.

### Gamepad

Bluetooth and USB gamepads work right away. The layout is that of current shooters, and it switches between menu and battle by itself:

| Gamepad | In battle |
|---|---|
| Left / right stick | Move / aim |
| RT / LT | Shoot / zoom and lock on |
| A | Jump |
| B | Crouch; hold for the dodge roll |
| X | Reload, use, enter vehicles |
| Y | Switch weapon |
| LB / RB | Grenade or second ability / switch secondary gear |
| L3 / R3 | Sprint / melee |
| Hold L3 in a vehicle | Look back |
| D-pad up | Order to fighters nearby: follow, hold, as you like |
| Back | Open an offered hero, press again to accept; hold to change the seat |
| Start | Pause |

If you prefer the former layout after the Wii buttons, switch **Gamepad like in current shooters** off in the settings. There, **L3 + R3** switches between MENU and AIM.

The gamepad vibrates with hits and explosions, or the phone if there is no gamepad. **Controls › Vibration** sets how strongly.

## 10. Graphics, sound and performance

### Start with a graphics profile

| Profile | For whom | What it does |
|---|---|---|
| **Performance** | older and weaker phones, such as a Redmi Note 9 Pro | the original resolution, little graphics memory |
| **Balanced** | most current phones | double resolution, which drops by itself when needed |
| **Quality** | strong devices | triple resolution, more room for HD textures |

On devices with less than about 7 GB of memory the app chooses **Performance** by itself at its first start.

### Single values

| Setting | In the game | Meaning |
|---|---|---|
| Internal resolution | `RESOLUTION` | `1x` is the original; higher values are sharper and demand more of the graphics chip. |
| Dynamic resolution | – | Lowers the resolution while the graphics cannot keep up, and raises it again afterwards. |
| Frame rate limit | – | `30` keeps the phone cooler and saves battery. The game runs at the same speed. Menus, map and pause have a limit of their own. |
| Show frames per second | `SHOW FPS` | A small counter in a corner. 60 is perfect, from 30 on it plays well. |
| Aspect ratio | `ASPECT *` | `4:3` as in the original, `16:9` and `21:9` as real widescreen, `Full` for exactly your screen, or automatic |
| Field of view | – | How much of your surroundings you see |
| Cinematic lighting | `LIGHTING` | Stronger colors and deeper shadows. “Cinematic” also lets bright lights glow and demands more of the graphics chip. |
| Floors and walls at a flat angle | – | Higher values are sharper and cost some performance. |
| Volume | `VOLUME` | In the app also separately for effects, speech and music |
| Audio buffer | `LATENCY *` | Raise it if the sound crackles. |
| VSync, vertex upload, threads | `VSYNC *`, `VERTEX *` | Leave them as they are unless somebody asks you for a test. |

Changes in the app take effect with the next start of the game. In the game under **CFG › GRAPHICS** everything without a `*` works at once; **SAVE** keeps it.

### Battles

Under **Settings › Battles** you decide how hard the bots make it for you (**Easy**, **Normal** or **Hard**), how many fight per team, how long a battle lasts at most and how many points win it. On weak phones, fewer bots are the easiest way to a higher frame rate.

### Fixes for the game

The prototype has mistakes of its own, such as a radar with colored squares or silent cutscenes. YubNub repairs the known ones. Under **Settings › Fixes for the game** you can switch each of them off and see the original.

All settings are also in the file `YubNub/config.toml`. Delete it to return to the defaults.

## 11. Mods

Mods are optional; the game runs without them. YubNub reads them straight from their `.zip` file and leaves your game files unchanged.

1. Open **Mods** and tap **Import mod ZIP**. Or copy the file to `YubNub/mods/` yourself.
2. Switch the mod on. Small labels show what it changes: textures, audio and video, UI and models.
3. Where two mods change the same file, the one further up wins. ▲ and ▼ change the order.
4. Start the game again.

**HD textures need memory.** 4K packs are meant for strong devices and never required. YubNub scales the images down to fit the memory you allow, but they still cost loading time. If the game becomes unstable or stutters, switch **HD textures** off or give them less memory.

How mods are built, and how to make your own, is in the [modding guide](../modding/MODDING_GUIDE_EN.md).

## 12. New versions

When you open the app, it asks at most every six hours whether there is a new version. If so, **Update available** appears with all changes:

- **Open release & builder** shows the project page in the browser. There you go your way of building once more.
- **Later** asks again next time.
- **Skip** stays quiet until the version after that.

The app downloads nothing and installs nothing. **Look for updates** on the bridge checks on demand.

## 13. When something does not work

| Problem | Solution |
|---|---|
| The app says that the `main.dol` does not fit. | The app only runs with the version it was built from (r2.91120a). Use the same `main.dol` as for the build. |
| The app reports missing files or an unfinished import. | Import the game files once more, completely, with the whole folder `sys`. |
| Colab stops in the middle of the build. | Start cell 5 again; what is finished stays. If the session is gone (“disconnected”), begin with cell 1. |
| Colab cannot load the builder package. | See whether the [releases page](https://github.com/DerFeineOtter/YubNub-Releases/releases) opens in your browser. |
| The picture stutters. | Choose the profile **Performance**, switch HD textures off and close other apps. Set fewer bots per team. If that is not enough, limit the frame rate to 30: that looks calmer than a constant change. |
| The phone gets hot. | Limit the frame rate to 30. |
| The sound crackles. | Raise the audio buffer to 80 or 120 ms. |
| The bots are too strong. | Set them to **Easy** under **Settings › Battles**. |
| A mod has no effect. | Start the game again and look at the labels of the mod. If it says “Source files only”, the game cannot read them. |
| The game pauses by itself. | After five minutes without input the virtual remote switches off. Press any button. |
| How do I quit the game? | Swipe the app away in the overview of recent apps. |
| The game crashes or shows errors. | Take a picture with **SHOT** in the game and tap **LOG**. After a crash, the app offers **Share the last crash report** at its next start. A photo of the message alone is rarely enough, please send the ZIP file. |

A report holds the log, screenshots and details of the device, but no game files and no saves.

---

YubNub is an unofficial, non-commercial fan project without any connection to the rights holders of the game. It contains no game files and no mods, and does not link to any.
