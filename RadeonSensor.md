# RadeonSensor · GPU temperature on macOS

**[Aluveitie](https://github.com/aluveitie)** created the original [RadeonSensor](https://github.com/aluveitie/RadeonSensor) and published [0.3.3](https://github.com/aluveitie/RadeonSensor/releases/tag/0.3.3) on March 3, 2023. The [main source file](https://github.com/aluveitie/RadeonSensor/blob/0.3.3/RadeonSensor/RadeonSensor.cpp) names Aluveitie. The temperature code builds on **Slice’s RadeonMonitor** from [FakeSMC](https://github.com/CloverHackyColor/FakeSMC3_with_plugins). The project also credits [SMCAMDProcessor](https://github.com/trulyspinach/SMCAMDProcessor).

The original repository is archived. Its handoff to NootInc now leads to [ChefKissInc/SMCRadeonSensors](https://github.com/ChefKissInc/SMCRadeonSensors), which points to [the successor project](https://git.chefkiss.dev/AppleHax/SMCRadeonSensors). The table below covers the original 0.3.3 release only.

## What it does

RadeonSensor reads the GPU temperature. RadeonGadget displays it in the menu bar. The optional SMCRadeonGPU plugin makes the reading available to monitoring tools through VirtualSMC. The original project lists macOS Catalina 10.15 or later and Lilu as requirements.

## Graphics cards

**Reported working by kaoskinkae — Radeon RX 560 (Polaris).** This is a personal report of temperature monitoring. The exact PCI ID and macOS build were not recorded.

The examples below match the [device ranges in RadeonCard.cpp](https://github.com/aluveitie/RadeonSensor/blob/0.3.3/RadeonSensor/RadeonCard.cpp) with [Dortania’s AMD model and PCI ID tables](https://dortania.github.io/GPU-Buyers-Guide/modern-gpus/amd-gpu.html). A matching ID indicates a code path for reading temperature. It cannot establish accuracy, graphics acceleration or compatibility with every macOS version.

| GPU family | Example Radeon cards | Example PCI device ID | Evidence |
| --- | --- | --- | --- |
| Polaris | **RX 560** | `67FF` | Owner report for the model |
| Polaris | RX 470, 480, 570, 580 | `67DF` | ID match |
| Vega 10 | RX Vega 56, 64 | `687F` | ID match |
| Vega 20 | Radeon VII | `66AF` | ID match |
| Navi 10 | RX 5600 XT, 5700, 5700 XT | `731F` | ID match |
| Navi 21 | RX 6800, 6800 XT | `73BF` | ID match |
| Navi 23 | RX 6600, 6600 XT | `73FF` | ID match |

The RX 580 2048SP and RX 590 GME with ID `6FDF` fall outside the original Polaris ranges. Earlier cards have separate code paths for Tahiti, Pitcairn, Verde, Hawaii, Tonga and other chips. Check the device ID before relying on a model name alone.

[Original author’s release archive](https://github.com/aluveitie/RadeonSensor/releases) · [Hackintool catalog example](https://github.com/kaoskinkae/hackintool-kexts)
