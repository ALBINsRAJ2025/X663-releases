# X663 releases

LineageOS 19.1 (Android 12.1) builds for the **Infinix Note 11 (X663)**,
MediaTek MT6768 / Helio G88.

Builds are published as GitHub Releases here. Each release lists its assets
(OTA zip, boot.img) and their sha256 checksums.

| | |
|---|---|
| Device tree | [android_device_infinix_X663](https://github.com/ALBINsRAJ2025/android_device_infinix_X663) |
| Vendor tree | [android_vendor_infinix_X663](https://github.com/ALBINsRAJ2025/android_vendor_infinix_X663) |
| Branch | `lineage-19.1` |

## Status

Builds complete. The device currently **stops at the Infinix splash**, so these
are debugging builds, not usable ROMs.

## Flashing

The OTA zip is for recovery sideload (`adb sideload`), not fastboot. `boot.img`
goes to the `boot` partition. Back up `boot` and `vbmeta` before flashing; the
images are signed with the AOSP test key, so the device must be unlocked with
verified boot disabled.
