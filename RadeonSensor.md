# RadeonSensor · GPU temperature on macOS

**[Aluveitie](https://github.com/aluveitie)** created the original [RadeonSensor](https://github.com/aluveitie/RadeonSensor) and published [0.3.3](https://github.com/aluveitie/RadeonSensor/releases/tag/0.3.3) on March 3, 2023. The [main source file](https://github.com/aluveitie/RadeonSensor/blob/0.3.3/RadeonSensor/RadeonSensor.cpp) names Aluveitie. The temperature code builds on **Slice’s RadeonMonitor** from [FakeSMC](https://github.com/CloverHackyColor/FakeSMC3_with_plugins). The project also credits [SMCAMDProcessor](https://github.com/trulyspinach/SMCAMDProcessor).

The original repository is archived. Its handoff to NootInc now leads to [ChefKissInc/SMCRadeonSensors](https://github.com/ChefKissInc/SMCRadeonSensors), which points to [the successor project](https://git.chefkiss.dev/AppleHax/SMCRadeonSensors). The GPU ID table below covers the original 0.3.3 release only.

## What it does

RadeonSensor reads the GPU temperature. RadeonGadget displays it in the menu bar. The optional SMCRadeonGPU plugin makes the reading available to monitoring tools through VirtualSMC. The original project lists macOS Catalina 10.15 or later and Lilu as requirements.

## macOS compatibility

**Confirmed by kaoskinkae on one system:** Radeon RX 560 (Polaris) temperature monitoring works with **aluveitie’s RadeonSensor on macOS Tahoe 26**. The precise macOS build, installed kext version and PCI ID were not recorded.

| macOS | RadeonSensor · aluveitie | SMCRadeonSensors 2.4.0 · ChefKiss |
| --- | --- | --- |
| Tahoe 26 | **RX 560 owner report** | Meets minimum, untested here |
| Sequoia 15 | Meets minimum | Meets minimum |
| Sonoma 14 | Meets minimum | Meets minimum |
| Ventura 13 | Meets minimum | Meets minimum |
| Monterey 12 | Meets minimum | Meets minimum |
| Big Sur 11 | Meets minimum | Meets minimum |
| Catalina 10.15 | Published minimum | Meets minimum |
| Mojave 10.14 | Below minimum | Published minimum |

“Meets minimum” refers only to the OS version. GPU drivers, the exact card and compatible dependencies still matter. The [original project](https://github.com/aluveitie/RadeonSensor#supported-gpus) lists Catalina or later. [ChefKiss 2.4.0](https://git.chefkiss.dev/AppleHax/SMCRadeonSensors/src/tag/2.4.0) lists Mojave or later, Lilu and VirtualSMC. Its [release notes](https://git.chefkiss.dev/AppleHax/SMCRadeonSensors/releases/tag/2.4.0) describe a single plugin replacing the older pair, without RadeonGadget.

## Graphics cards

The examples below match the [device ranges in RadeonCard.cpp](https://github.com/aluveitie/RadeonSensor/blob/0.3.3/RadeonSensor/RadeonCard.cpp) with [Dortania’s AMD model and PCI ID tables](https://dortania.github.io/GPU-Buyers-Guide/modern-gpus/amd-gpu.html). A matching ID indicates a code path for reading temperature. It cannot establish accuracy, graphics acceleration or compatibility with every macOS version.

| GPU family | Example Radeon cards | Example PCI device ID | Evidence |
| --- | --- | --- | --- |
| Polaris | **RX 560** | `67FF` | Owner report · macOS Tahoe 26 |
| Polaris | RX 470, 480, 570, 580 | `67DF` | ID match |
| Vega 10 | RX Vega 56, 64 | `687F` | ID match |
| Vega 20 | Radeon VII | `66AF` | ID match |
| Navi 10 | RX 5600 XT, 5700, 5700 XT | `731F` | ID match |
| Navi 21 | RX 6800, 6800 XT | `73BF` | ID match |
| Navi 23 | RX 6600, 6600 XT | `73FF` | ID match |

The RX 580 2048SP and RX 590 GME with ID `6FDF` fall outside the original Polaris ranges. Earlier cards have separate code paths for Tahiti, Pitcairn, Verde, Hawaii, Tonga and other chips. Check the device ID before relying on a model name alone.

## Release history

**Original project · [RadeonSensor 0.3.3](https://github.com/aluveitie/RadeonSensor/releases/tag/0.3.3)** is the final stable release by aluveitie. Its archive contains `RadeonSensor.kext` and `SMCRadeonGPU.kext`.

| Published | Release | Status |
| --- | --- | --- |
| 2021-10-03 | [0.1.0](https://github.com/aluveitie/RadeonSensor/releases/tag/0.1.0) | Pre-release |
| 2021-10-06 | [0.1.1](https://github.com/aluveitie/RadeonSensor/releases/tag/0.1.1) | Pre-release |
| 2021-10-06 | [0.1.2](https://github.com/aluveitie/RadeonSensor/releases/tag/0.1.2) | Pre-release |
| 2021-11-01 | [0.2.0](https://github.com/aluveitie/RadeonSensor/releases/tag/0.2.0) | Pre-release |
| 2021-11-04 | [0.3.0](https://github.com/aluveitie/RadeonSensor/releases/tag/0.3.0) | Pre-release |
| 2021-11-07 | [0.3.1](https://github.com/aluveitie/RadeonSensor/releases/tag/0.3.1) | Stable |
| 2023-02-15 | [0.3.2](https://github.com/aluveitie/RadeonSensor/releases/tag/0.3.2) | Pre-release |
| 2023-03-03 | [0.3.3](https://github.com/aluveitie/RadeonSensor/releases/tag/0.3.3) | Stable |

**Successor · [SMCRadeonSensors 2.4.0](https://git.chefkiss.dev/AppleHax/SMCRadeonSensors/releases/tag/2.4.0)** is the latest stable version checked on December 13, 2026. The [ChefKiss release](https://github.com/ChefKissInc/SMCRadeonSensors/releases/tag/2.4.0) provides separate DEBUG and RELEASE builds. The RELEASE archive contains a single `SMCRadeonSensors.kext` reporting version 2.4.0. The RX 560 report above applies only to the original project.

| Published | Release | Status |
| --- | --- | --- |
| 2023-06-24 | [1.0.0](https://github.com/ChefKissInc/SMCRadeonSensors/releases/tag/v1.0.0) | Stable |
| 2023-07-08 | [1.1.0](https://github.com/ChefKissInc/SMCRadeonSensors/releases/tag/v1.1.0) | Stable |
| 2023-09-13 | [1.2.0](https://github.com/ChefKissInc/SMCRadeonSensors/releases/tag/v1.2.0) | Stable |
| 2023-09-16 | [1.3.0](https://github.com/ChefKissInc/SMCRadeonSensors/releases/tag/v1.3.0) | Stable |
| 2024-04-20 | [2.0.0](https://github.com/ChefKissInc/SMCRadeonSensors/releases/tag/v2.0.0) | Stable |
| 2024-05-25 | [2.1.0](https://github.com/ChefKissInc/SMCRadeonSensors/releases/tag/v2.1.0) | Stable |
| 2024-05-25 | [2.2.0](https://github.com/ChefKissInc/SMCRadeonSensors/releases/tag/v2.2.0) | Stable |
| 2024-08-30 | [2.3.0](https://github.com/ChefKissInc/SMCRadeonSensors/releases/tag/v2.3.0) | Stable |
| 2024-10-27 | [2.3.1](https://github.com/ChefKissInc/SMCRadeonSensors/releases/tag/2.3.1) | Stable |
| 2025-11-14 | [2.4.0](https://github.com/ChefKissInc/SMCRadeonSensors/releases/tag/2.4.0) | Stable |

[Verified archive checksums](https://github.com/kaoskinkae/kaoskinkae/blob/main/KEXTS.md#aluveitieradeonsensor--033)

[Original author’s release archive](https://github.com/aluveitie/RadeonSensor/releases) · [Hackintool catalog example](https://github.com/kaoskinkae/hackintool-kexts)
