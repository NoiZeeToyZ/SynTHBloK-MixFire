# MIX FIRE EDITION

A free VCV Rack 2 module by **NoiZee ToyZ**, part of **[SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK)**.

> **To use it, install SynTHBloK.** This repo shows the module's code, pictures and history. The module itself ships
> in SynTHBloK 2.4.1, the one free plugin with all 31 NoiZee ToyZ modules, so it never shows up twice in your rack.
> In VCV Rack: **Library**, search **SynTHBloK**, **Add**. Or download it from the [SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases).

<img src="images/Mix24.png" height="380" alt="MIX-6 Fire Edition in VCV Rack"> <img src="images/Mix8.png" height="380" alt="MIX-8 Fire Edition in VCV Rack"> <img src="images/Mix12.png" height="380" alt="MIX-12 Fire Edition in VCV Rack">

Three stereo mixers that work the same way: **MIX-6**, **MIX-8** and **MIX-12**, with six, eight and twelve channels. Every channel has its own tone, drive and compression, and there is a built-in effect to share.

## First patch

1. Patch each sound into a channel's **L** jack, and **R** too if it is stereo. One cable plays in mono.
2. Patch **L** and **R** under **ROW CV / MAIN OUT** to your audio module.
3. Set the levels with **LVL**.
4. For the effect, turn up **SEND** on a channel, pick a **PROGRAM** and set **RETURN**.

## Each channel

| Control | What it does |
|---|---|
| **LVL** | Level, up to +6 dB |
| **PAN** or **WID** | Left to right, or stereo width |
| **TILT** | Darker or brighter |
| **DRIVE** | Dirt |
| **AIR** | Sparkle at the top |
| **GLUE** | Compression |
| **SEND** | How much goes to the effect |
| **MUTE**, **SOLO** | Silence this channel, or hear only this one |

The small screen above the jacks names what is plugged in. Right-click to choose PAN or WIDTH for each channel.

## Aux FX

| Control | What it does |
|---|---|
| **PROGRAM** | OFF, ROOM, HALL, PLATE, ECHO, PING-PONG, CHORUS or FLANGER |
| **P1**, **P2**, **P3** | Change with the program. The screen names them, for example SIZE, DAMP and PRE. |
| **RETURN** | Level of the effect |
| **SND**, **RTN** (jacks) | Send to your own effect, and bring it back |

## Master

| Control | What it does |
|---|---|
| **LVL** | Overall level |
| **WIDTH** | Stereo width |
| **TILT** | Darker or brighter |
| **GLUE** | Compression on the whole mix |
| **CLIP** | Soft clipping on the whole mix |

The **LEVELS** screen shows every channel and the output, with the peak and a clip light. Click it to reset them.

## Row CV

**LVL**, **PAN**, **TILT**, **DRIVE**, **AIR** and **GLUE** each move that knob on every channel at once.

## In this repo

Modules: **MIX-6 Fire Edition**, **MIX-8 Fire Edition**, **MIX-12 Fire Edition**. Code as in SynTHBloK 2.4.1:

- [`src/BoldFont.hpp`](src/BoldFont.hpp)
- [`src/JackLed.hpp`](src/JackLed.hpp)
- [`src/JackRings.hpp`](src/JackRings.hpp)
- [`src/KnobTicks.hpp`](src/KnobTicks.hpp)
- [`src/ModulePictures.hpp`](src/ModulePictures.hpp)
- [`src/NztGrayKnob.hpp`](src/NztGrayKnob.hpp)
- [`src/NztTitleFont.hpp`](src/NztTitleFont.hpp)
- [`src/OledUi.hpp`](src/OledUi.hpp)
- [`src/SharedSlot.hpp`](src/SharedSlot.hpp)
- [`src/SongLink.hpp`](src/SongLink.hpp)
- [`src/SourceOled.hpp`](src/SourceOled.hpp)
- [`src/SynTHBloKMix12.cpp`](src/SynTHBloKMix12.cpp)
- [`src/SynTHBloKMix24.cpp`](src/SynTHBloKMix24.cpp)
- [`src/SynTHBloKMix24.hpp`](src/SynTHBloKMix24.hpp)
- [`src/SynTHBloKMix24_fx.hpp`](src/SynTHBloKMix24_fx.hpp)
- [`src/SynTHBloKMix24_layout.hpp`](src/SynTHBloKMix24_layout.hpp)
- [`src/SynTHBloKMix8.cpp`](src/SynTHBloKMix8.cpp)
- [`src/UserHold.hpp`](src/UserHold.hpp)
- [`src/plugin.hpp`](src/plugin.hpp)

To build it, build the whole plugin: [NoiZeeToyZ/SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK) (`make`, `make dist`, `make install`).

## History

- [This repo's history](https://github.com/NoiZeeToyZ/SynTHBloK-MixFire/commits): from when MIX FIRE EDITION was its own plugin, then these updates from SynTHBloK
- [Every change to `src/SynTHBloKMix12.cpp` in SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK/commits/master/src/SynTHBloKMix12.cpp)
- [Every change to `src/SynTHBloKMix24.cpp` in SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK/commits/master/src/SynTHBloKMix24.cpp)
- [Every change to `src/SynTHBloKMix8.cpp` in SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK/commits/master/src/SynTHBloKMix8.cpp)
- [All SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases)

## Licence

GPL-3.0-or-later (see `LICENSE.txt`). The SynTHBloK and NoiZee ToyZ names and logos are not covered by the licence.

[NoiZee ToyZ on GitHub](https://github.com/NoiZeeToyZ) · [noizeetoyz.liquidnick.com](https://noizeetoyz.liquidnick.com)
