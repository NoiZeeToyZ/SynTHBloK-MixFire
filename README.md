# MIX FIRE EDITION

A free VCV Rack 2 module by **NoiZee ToyZ**, part of **[SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK)**.

> **To use it, install SynTHBloK.** This repo shows the module's code, pictures and history. The module itself ships
> in SynTHBloK 2.4.1, the one free plugin with all 31 NoiZee ToyZ modules, so it never shows up twice in your rack.
> In VCV Rack: **Library**, search **SynTHBloK**, **Add**. Or download it from the [SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases).

<img src="images/Mix24.png" height="380" alt="MIX-6 Fire Edition in VCV Rack"> <img src="images/Mix8.png" height="380" alt="MIX-8 Fire Edition in VCV Rack"> <img src="images/Mix12.png" height="380" alt="MIX-12 Fire Edition in VCV Rack">

The Fire Edition mixer comes in three sizes: MIX-8 with eight stereo channels, the smaller MIX-6, and MIX-12 for a full rack. Every strip has level, pan or width, tilt, drive, air, glue and an FX send, with fire-coloured knob rings that move from yellow through orange to deep red as the value or incoming CV rises, and mute and solo buttons that light when on. An OLED levels display shows every channel as L and R bars, plus the master in dBFS with peak hold and a clip lamp. The master section adds width, tilt, glue and clip trim, and row CV inputs move a whole row of knobs at once. Onboard FX has a program selector (room, hall, plate, echo, ping-pong, chorus, flanger) with its own OLED and a return level, or patch the FX send and return jacks to run an outside effect. MIX-8 and MIX-12 also have AUTO TRIM.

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
