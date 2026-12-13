# Adding a kext repository to Hackintool

[Hackintool 5.0.13 · Spanish localization review](https://github.com/kaoskinkae/Hackintool-es) · [Upstream request #262](https://github.com/benbaker76/Hackintool/issues/262)

> **Original work and credits**
>
> **headkaze (Ben Baker)** develops [Hackintool](https://github.com/benbaker76/Hackintool). **aluveitie** created [RadeonSensor](https://github.com/aluveitie/RadeonSensor). This walkthrough shows how to add the latter to a local copy of the former.

[![focus · RadeonSensor](https://img.shields.io/badge/focus-RadeonSensor-166b72?style=flat)](https://github.com/kaoskinkae/hackintool-kexts#readme)

This example adds [RadeonSensor](https://github.com/aluveitie/RadeonSensor) to Hackintool's local kext catalog. Check the project's releases first so you can match the entry to the published asset names.

[RadeonSensor · Authors, RX 560 report, GPU compatibility and all 18 releases](https://github.com/kaoskinkae/RadeonSensor-Info)

## Upstream releases · 2026-12-13

[aluveitie/RadeonSensor 0.3.3](https://github.com/aluveitie/RadeonSensor/releases/tag/0.3.3) is the final original release and includes RadeonSensor and SMCRadeonGPU. The successor is [SMCRadeonSensors 2.4.0](https://git.chefkiss.dev/AppleHax/SMCRadeonSensors/releases/tag/2.4.0). Match the archive name to the catalog entry.

[Verified package names, authors and checksums](https://github.com/kaoskinkae/kaoskinkae/blob/main/KEXTS.md)

## Edit a copy of the app

Changing a signed app bundle can invalidate its signature. Keep the original application intact. An update may replace your customized catalog.

1. Quit Hackintool. In Finder, right-click the copy and choose **Show Package Contents**.
2. Open `Contents/Resources/Kexts/kexts.plist` in a property list editor. If the file is absent, check your version's bundle layout.
3. Duplicate an entry with a similar release format. Keep the original entry and edit only the duplicate.

| Key | Example value |
| --- | --- |
| Description | Kext and Gadget to show Radeon GPU temperature on macOS |
| Name | RadeonSensors |
| ProjectUrl | https://github.com/aluveitie/RadeonSensor |
| Type | kext |

## Verify the entry

Save the file and reopen the copy. Look for **RadeonSensors** in the kext list. If the entry appears but no download is available, check the release naming scheme and compare the other fields with a working entry. If the app fails to launch, restore the original copy.

![AppIcon](https://github.com/user-attachments/assets/7913aaf2-6043-4b42-a2be-e70ba79716f4)

![Screenshot](https://github.com/user-attachments/assets/18687578-4a1e-4605-807c-db443466c4b9)

![Screenshot](https://github.com/user-attachments/assets/e0f654a9-66a8-4a05-8be4-062fa4d17e2a)

![Screenshot](https://github.com/user-attachments/assets/ad687e11-8a47-44b3-bae4-2a7d4a1a1918)

[![GitHub · kaoskinkae | YouTube · Hackintosh España — More than a club...](https://raw.githubusercontent.com/kaoskinkae/kaoskinkae/main/assets/signature.svg)](https://www.youtube.com/channel/UC9ZWGmlQehkUruNIhNRYwBw)
