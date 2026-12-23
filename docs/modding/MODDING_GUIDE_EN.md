# Using and Making Mods for YubNub

*As of Beta 0.0.1 · [Deutsche Anleitung](MODDING_GUIDE_DE.md)*

YubNub loads mods straight from their `.zip` file. The game files in `DATA/` or `YubNub/game/` stay unchanged: switch a mod off and the game is as it was before. Without mods, YubNub behaves exactly as if the system did not exist.

**Contents**

1. [Installing mods](#1-installing-mods)
2. [What a mod can change](#2-what-a-mod-can-change)
3. [Memory and performance](#3-memory-and-performance)
4. [Making your own textures](#4-making-your-own-textures)
5. [Replacing sounds, videos and interface](#5-replacing-sounds-videos-and-interface)
6. [Packing a ZIP](#6-packing-a-zip)
7. [Troubleshooting](#7-troubleshooting)
8. [Rights and sharing](#8-rights-and-sharing)

## 1. Installing mods

**On the phone:** choose **Mods › Import mod ZIP** in the app, or copy the file to `YubNub/mods/`.

**On the PC:** put the `.zip` file into the folder `mods` next to `swbf3_runner.exe`. An extracted folder works too.

Each `.zip` file and each folder directly in `mods` is **one** mod. It may hold everything at once: textures, sounds and interface.

The order is kept in `mods/mods.toml`. The app writes that file itself; on the PC you can edit it by hand:

```toml
[[mod]]
name = "My textures.zip"
enabled = true

[[mod]]
name = "Other music"
enabled = false
```

Where two mods change the same file, **the one further up wins**. New mods are added at the end and are switched on. Changes take effect with the next start of the game.

## 2. What a mod can change

| Kind | Files | Note |
|---|---|---|
| **Textures** | `tex1_….png`, `.dds`, `.tga` | In any folder of the mod; only the file name counts |
| **Sounds** | `.dsp` | The console's format: one channel, ADPCM |
| **Videos** | `.thp` | The console's format |
| **Interface and models** | `.war` and other finished files of the disc | Have to be compiled for the game |

**Without effect are:**

- `.res` files. They are source files of the developers. The game only reads what is compiled from them. The app marks such mods with “Source files only”.
- Changed programs (`.dol`). YubNub only runs the code it was built from.
- Archives inside the archive. Extract them first.

## 3. Memory and performance

HD and 4K textures are always optional. They take graphics memory in addition to the textures of the game:

| Memory for HD textures | Largest edge | Meant for |
|---|---|---|
| up to 128 MB | 512 pixels | weaker phones |
| up to 384 MB | 1024 pixels | current phones (default: 256 MB) |
| up to 1024 MB | 2048 pixels | strong phones, PCs (default on the PC) |
| above | 4096 pixels | PCs with plenty of graphics memory |

YubNub scales larger images down while loading, so the limit is never exceeded. When memory gets short, whatever has been out of sight the longest leaves first. Images are read in the background: until one is ready, you briefly see the game's own texture.

In `config.toml`:

```toml
[mods]
enabled = true                    # false: play without any mod

[display]
custom_textures = true            # false: only sounds, videos and interface from mods
custom_texture_budget_mb = 256
```

## 4. Making your own textures

### Get templates from your own game

1. Switch **Settings › Export textures** on. On the PC: `dump_textures = true` under `[display]`.
2. Play the part whose textures you want to change. Each texture is written once as a `.png` to `YubNub/texture_dump/` (on the PC: `texture_dump`).
3. Switch the export off again. It costs performance and space.

### What the file name means

```text
tex1_128x128_m_0123456789abcdef_fedcba9876543210_9.png
     │       │ │                │                └ format of the texture on the console
     │       │ │                └ checksum of the palette (only for formats with one)
     │       │ └ checksum of the image data
     │       └ “_m”: the texture has smaller levels (mipmaps)
     └ size in the game, not that of your image
```

**Do not change the name.** YubNub recognizes the texture by it. A `$` in place of a checksum matches any. That helps with fonts and displays whose palette changes.

### Edit the image

- Double or quadruple width and height. Keep the proportions, or the image looks distorted.
- Leave transparent parts transparent. With masks and glows, the actual shape is often in the alpha channel.
- Use edges that are a multiple of 4, ideally powers of two.

### Which format?

| Format | Good for | |
|---|---|---|
| **PNG** | starting out, small mods | Lossless, but takes four times as much graphics memory as BC7 |
| **DDS with BC7** | large packs | Little memory and quick to load. Include the smaller levels (mipmaps). |
| **DDS with BC1 or BC3** | large packs for older devices | BC1 for images without transparency, BC3 for those with it |
| **TGA** | exchange with older programs | 24 or 32 bits |

If a phone cannot show BC textures directly, YubNub converts them while loading. That works but takes more memory. Where PNG and TGA files lack mipmaps, YubNub makes them itself.

## 5. Replacing sounds, videos and interface

YubNub lays your files over those of the disc. To tell it which one is meant, rebuild the folders of the disc, beginning with `files`:

```text
My mod/
└── files/
    └── <folders as in DATA/files>/
        └── <file name as in the original>
```

The mod may then also hold files that the disc does not have. Upper and lower case do not matter, and new files may be larger or smaller than the old ones.

**Without `files`**, YubNub goes by the file name:

- Sounds and videos replace **every** file of the same name.
- Other files are only replaced if it is clear which one is meant. It helps to include at least the last folders.

Mods with a Riivolution description (`.xml`) work for simple entries of the kinds `file` and `folder`.

**For your own sounds** you need a program that writes the console's `.dsp` files: one channel, preferably 32,000 Hz. Keep the length of the original where the sound belongs to a sequence.

## 6. Packing a ZIP

```text
My mod.zip
├── textures/
│   ├── tex1_….dds
│   └── tex1_….dds
├── files/
│   └── …
└── README.txt
```

- Use the normal ZIP function of your system. YubNub cannot read encrypted archives, `.7z` or `.rar`.
- PNG and DDS files may be stored without compression. That loads slightly faster.
- The name of the `.zip` file is the name of the mod in the list.
- Texts and preview pictures do no harm. YubNub leaves alone whatever it does not know.

## 7. Troubleshooting

| Problem | Reason and solution |
|---|---|
| The mod is missing in the list. | It has to be directly in `mods`, not in another folder. |
| “Cannot be read” | The archive is damaged, encrypted or not a real ZIP file. Pack it again. |
| A texture does not change. | Compare its name with the export from your game. Is another mod further up that changes the same one? |
| Textures appear after a moment. | That is normal, they load in the background. DDS is faster than PNG. |
| Textures are blurred. | The memory limits their size, see [Memory and performance](#3-memory-and-performance). |
| The game stutters or crashes. | Give the HD textures less memory or switch them off. Switch mods off one by one to find the cause. |

At the start, the log in `logs/latest.log` names each mod it found, the number of its textures and replaced files, and every file that could not be read.

## 8. Rights and sharing

- This project contains no mods and no game files and does not link to any. Please do not ask for them in bug reports.
- Exported textures belong to the rights holders of the game. Use them as templates on your own device and do not pass them on.
- Only share images and sounds that you made yourself or have permission for. Respect the terms of other people's mods.
