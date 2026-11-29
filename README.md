# SynTHBloK MIX Fire Edition

[![Fuzz test](https://github.com/NoiZeeToyZ/SynTHBloK-MixFire/actions/workflows/fuzz.yml/badge.svg)](https://github.com/NoiZeeToyZ/SynTHBloK-MixFire/actions/workflows/fuzz.yml)

A free VCV Rack 2 plugin by **NoiZee ToyZ** (part of the SynTHBloK series).

![MIX-6 Fire Edition](images/Mix24.png)
![MIX-8 Fire Edition](images/Mix8.png)
![MIX-12 Fire Edition](images/Mix12.png)

| Module | What it does |
|---|---|
| **MIX-6 Fire Edition** | Six-channel stereo mixer with per-channel tilt, drive, air and glue, mute/solo, meters and an aux FX bus |
| **MIX-8 Fire Edition** | Eight-channel stereo mixer with per-channel tilt, drive, air and glue, mute/solo, meters and an aux FX bus |
| **MIX-12 Fire Edition** | Twelve-channel stereo mixer with per-channel tilt, drive, air and glue, mute/solo, meters and an aux FX bus |

## Install

In VCV Rack 2: **Library**, search **SynTHBloK MIX Fire Edition**, **Add**.

## Build

```
make RACK_DIR=/path/to/Rack-SDK   # or: make dist / make install
```

## Testing

Every module is fuzz-tested on each change and weekly: built with AddressSanitizer + UBSan and given thousands of random actions (knobs, 0-16 channel inputs, NaN / Inf voltages, sample-rate changes, reset / bypass, save + load). See the Fuzz badge above. It uses the public [Module Fuzzer for VCV Rack](https://github.com/marketplace/actions/module-fuzzer-for-vcv-rack) GitHub Action.

## Licence

GPL-3.0-or-later (see `LICENSE.txt`). The SynTHBloK and NoiZee ToyZ names and logos are not covered by the licence.
