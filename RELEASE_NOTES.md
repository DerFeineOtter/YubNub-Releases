<p align="center"><img src="assets/saber-blue.svg" width="100%" alt=""></p>

# Release notes

All builds are on the [releases page](https://github.com/DerFeineOtter/YubNub-Releases/releases). None of them contains game files.

## Episode Alpha III: The Sound Awakens

`v0.1.0-android-alpha3` · 22 December 2026

The first YubNub build with sound, and the first made for playing with your thumbs.

**You need your own unpacked game files.** The APK contains none. New here? Start with the [quick setup](docs/TESTER_GUIDE_NO_PC.md).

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

### Installing

**From Alpha 1 or 2:** install the new APK over the old app. Game files, settings and saves stay in place.

**To see the new settings:** your old `YubNub/config.toml` is kept and works, but doesn't list them. Delete the file and the app creates a new one with every option explained (in German).

This build still uses the temporary test signature. A later one will switch to a permanent signature, and you will then have to uninstall the app once. Your `YubNub/` folder stays.

### Please test

Sound, touch controls, gyro aiming and updates have not been tried on a real phone yet. Most helpful would be a **LOG** report from a space battle and one after folding or switching headphones.

### Known issues

Capes can look stretched, the in-game radar shows squares instead of icons, and part of the ship is missing in the campaign intro. Large battles can still drop below 30 FPS on phones. After five minutes without input the game pauses until you press a button.

<p align="center"><img src="assets/saber-green.svg" width="100%" alt=""></p>

## Episode Alpha II: Order in the Ranks

`v0.1.0-android-alpha2` · 22 December 2026 · not available here

### What's new

- Characters and buildings stand in the right place
- About 20% more FPS than the build before it (measured on Windows)
- Saving takes much less time

### Fixed

- The crash when folding the phone or switching displays
- Wrong textures and colors in several places

<p align="center"><img src="assets/saber-red.svg" width="100%" alt=""></p>

## Episode Alpha I: A New Port

`v0.1.0-android-alpha1` · 22 December 2026 · not available here

The first build that runs on Android phones: title screen, menus and training mission, with touch controls, gamepad support, screenshots and bug reports. It had no sound.
