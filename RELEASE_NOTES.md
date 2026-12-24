<p align="center"><img src="assets/saber-blue.svg" width="100%" alt=""></p>

# Release notes

There are no downloads: you [build the app yourself](README.md#build-the-app) from your own game files.

## Episode Beta II: Hyperdrive Overhaul

`v0.0.2-beta` · 24 December 2026 · [all details and numbers, also in German](https://github.com/DerFeineOtter/YubNub-Releases/releases/tag/v0.0.2-beta)

### What's new

- A rebuilt recompiler and threads of their own for game, graphics and sound: full battles on a PC went from about 40 to 60 FPS
- Direct aiming with mouse, stick and finger instead of the Wii pointer, which stays in the menus
- Two sticks to fly starships with on the touch screen
- First person, adjustable field of view, 21:9 and the exact shape of your screen
- Bots that shoot, flank and drive, with three levels of difficulty
- Cinematic lighting, Force lightning, engines and trails for all ships
- Squad orders, looking back from a vehicle, and rumble
- Number of bots, length of a battle and points to win in the settings
- Separate volumes for effects, speech and music
- Saves are backed up before every write

### Fixed

- Capes and kamas that floated or were shifted (X1, Lando, Dooku), and X2's arms in the prologue
- Black spawn maps on Death Star II, Star Destroyer and Invisible Hand
- The floor plan is back on the radar in all 15 places
- AT-RT, gunship, AAC-3 and Nebulon frigate no longer fall apart in the distance
- The prologue no longer stops when there are too many figures, and missions have fewer dead ends
- Galactic Conquest runs to its end, and a second one starts with a fresh map
- Long battles no longer run out of sounds
- Jammed objects no longer slow the game down

### Known issues

This version has not been tried on real phones yet, only on a PC and in the Android emulator. Large battles can still drop below 30 FPS on phones. Battles are much tougher than before; the bots have an Easy setting. The campaign has not been played by hand from start to end. After five minutes without input the game pauses until you press a button.

<p align="center"><img src="assets/saber-red.svg" width="100%" alt=""></p>

## Episode Beta I: The Bots Awaken

`v0.0.1-beta` · 23 December 2026

### What's new

- New start page “command bridge” with bridge, mods, settings and controls, in German and English
- Import game files in the app, from a folder or a ZIP file
- Back up and restore saves
- Optional mods straight from ZIP files: HD textures, sounds, videos and interface
- Graphics profiles, dynamic resolution, and a limit of 30 or 60 frames per second
- New touch buttons HERO, SEAT and ITEM, and a gamepad layout like in current shooters
- One tap is enough on the title screen
- Builder for Linux and macOS, and a Colab notebook without a GitHub account

### Fixed

- Bots keep moving and fighting, drivers free themselves, and starfighters stay in the battle
- Music plays during battles
- Levels on the ground have a sky instead of black
- Dark maps keep some basic light
- The spawn map shows the right names, and ranks and classes in the choice of characters are readable
- The whole ship is visible in the campaign intro
- Black picture on some phones with Adreno graphics, such as the Redmi Note 9 Pro
- Incomplete game files are noticed instead of causing a crash later
- Less crackling in the sound after loading

### Known issues

Large battles can still drop below 30 FPS on phones. The spawn map stays black on Death Star II, Star Destroyer and Invisible Hand; choosing a spawn point works anyway. After five minutes without input the game pauses until you press a button.

<p align="center"><img src="assets/saber-green.svg" width="100%" alt=""></p>

## Episode Alpha IV: A New Build

`v0.1.0-android-alpha4` · 22 December 2026

### What's new

- Build the app yourself, on your phone with [Google Colab](https://colab.research.google.com/github/DerFeineOtter/YubNub-Releases/blob/main/build_android_colab.ipynb) or on a Windows PC
- Higher internal resolution: 2x, 3x or 4x the original
- Optional FPS counter
- Graphics and sound settings on the start page and in the game under CFG
- The app only tells you about new versions. It no longer downloads or installs anything.

### Fixed

- Cutscenes have sound again after "Resume Campaign"
- The cape sits on the shoulders instead of floating above the character
- The radar shows icons instead of colored squares

### Known issues

Part of the ship is missing in the campaign intro. Large battles can still drop below 30 FPS on phones. After five minutes without input the game pauses until you press a button.

<p align="center"><img src="assets/saber-blue.svg" width="100%" alt=""></p>

## Episode Alpha III: The Sound Awakens

`v0.1.0-android-alpha3` · 22 December 2026 · no longer available

The first YubNub build with sound, and the first made for playing with your thumbs.

### What's new

- Sound: music, voices and effects, also over Bluetooth headphones
- New touch controls with a floating joystick, fixed crosshair and drag-to-aim
- Three layouts: SHOOTER, CLAW (four fingers) and CLASSIC (Wii Remote buttons)
- CFG button to adjust the controls while you play
- Optional gyro aiming
- Real 16:9 widescreen, off by default
- Smoother battles
- The app now finds and installs updates by itself

### Fixed

- The pause menu no longer opens and closes by itself
- Pausing quickly many times no longer crashes the game
- Buttons no longer get stuck after folding, interruptions or unplugging a gamepad

### Known issues

Capes can look stretched, the in-game radar shows squares instead of icons, and part of the ship is missing in the campaign intro. Large battles can still drop below 30 FPS on phones. After five minutes without input the game pauses until you press a button.

<p align="center"><img src="assets/saber-green.svg" width="100%" alt=""></p>

## Episode Alpha II: Order in the Ranks

`v0.1.0-android-alpha2` · 22 December 2026

### What's new

- Characters and buildings stand in the right place
- About 20% more FPS than the build before it (measured on Windows)
- Saving takes much less time

### Fixed

- The crash when folding the phone or switching displays
- Wrong textures and colors in several places

<p align="center"><img src="assets/saber-red.svg" width="100%" alt=""></p>

## Episode Alpha I: A New Port

`v0.1.0-android-alpha1` · 22 December 2026

The first build that runs on Android phones: title screen, menus and training mission, with touch controls, gamepad support, screenshots and bug reports. It had no sound.
