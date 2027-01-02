# SXSG-Native (fork)

Fork of **[SFEZSergey/SXSG-Native](https://github.com/SFEZSergey/SXSG-Native)**: a native arm64 Android port of **Sonic X Shadow Generations** (`01005EA01C0FC000`), running both **Shadow Generations** and **Sonic Generations** through a Horizon OS HLE runtime and an NVN-to-Vulkan backend built on [nx2android](https://github.com/shirai91/nx2android) and [nxnative](https://github.com/seedds/nxnative).

> **Bring your own legally dumped v0 (`1.00`) `.nsp` or `.xci` and `prod.keys`.**
> This repository contains no copyrighted game assets, ROMs/NSPs/XCIs, keys, shaders, or APKs.
> Never upload your extracted game folder to a public repository.

## What this fork adds

- **Native mode:** use an already extracted game folder (RomFS and add-on contents) in place, without copying it again. The idea comes from [BOTWRecompAndroid](https://github.com/mamcjr/BOTWRecompAndroid), adapted here for this port.
- **Sharp HUD:** the HUD and menus are not affected by the game's resolution and are drawn at the window size. The idea comes from [BOTWRecompAndroid](https://github.com/mamcjr/BOTWRecompAndroid), adapted here for this port.

## Requirements

- **OS:** Android 10+ (`arm64-v8a`)
- **RAM:** 4+ GB (automatic `Low` survival tier on 4 GB; 6–8+ GB recommended)
- **GPU:** Vulkan 1.1+ (Adreno, ARM Mali and Samsung Xclipse, as in upstream)
- **Storage:** **15+ GB** free after unpacking (**~20 GB** recommended during first-run extraction)

## Upstream features

- **Dual-game support:** Shadow Generations and Sonic Generations (`30` / `60` / `120 FPS`, `360p`–`1080p`, `0.50x`–`1.00x` 3D scale, `Low` / `Medium` / `High` presets, FSR 1.0).
- **LSFG frame generation (`2x` / `3x`)** with an imported `Lossless.dll`.
- **Update and DLC installer** for `.nsp` / `.xci` updates and `.nsp` DLCs.
- **Nintendo / Xbox / PlayStation layouts** with matching virtual gamepad themes and automatic controller detection.
- **Automatic optimization** tiers for 4 GB RAM, older Adreno, Mali and Xclipse devices.
- **SD card and save manager** with save export and import.

## Quick start

1. Install the APK.
2. Launch the app and select your **v0 (`1.00`) `.nsp` or `.xci`** dump and **`prod.keys`** (optionally also an Update and DLC `.nsp` files), or point it to an already extracted folder.
3. Tap **Unpack**. When extraction finishes, the game starts automatically.

## Logs

Runtime logs are saved to `/sdcard/Android/media/org.nx2a.t01005ea01c0fc000/log.txt` (`log.prev.txt` for the previous run). When reporting a problem, attach the log.

## Verified target builds

| Game | Version | Main Build ID |
|---|---|---|
| **Shadow Generations** (Program 0) | v0 (`1.00`) | `29245e5bfa9bc355b168da16e9346b2a` |
| **Sonic Generations** (Program 1) | v0 (`1.00`) | `cf18321e388fe490cdf35e548c70716f` |

## Credits

- **[SFEZSergey](https://github.com/SFEZSergey)**, creator of the original [SXSG-Native](https://github.com/SFEZSergey/SXSG-Native), on which this fork is based.
- **Claude** (Anthropic), which wrote and tested the other patches and the build workflow of this fork.
- [nx2android](https://github.com/shirai91/nx2android) and [nxnative](https://github.com/seedds/nxnative).
- **[mamcjr](https://github.com/mamcjr)**, creator of **[BOTWRecompAndroid](https://github.com/mamcjr/BOTWRecompAndroid)**: native mode and the Sharp HUD were built taking inspiration from this project, and the LSFG Vulkan compute integration (GPL-3.0-or-later) was adapted from it together with `lsfg-vk`. Thank you to mamcjr and to the authors of the projects it builds on.

