# Samsung Galaxy A20s — Pixel Experience Plus (Odin)

This repository documents the Pixel Experience Plus Android 13 GSI installation on the Samsung Galaxy A20s (SM-A207F/DS) using Odin.

## How to install

**[Open the complete step-by-step installation guide](INSTALL.md)** — includes preparation, bootloader unlocking, GSI download, image extraction and renaming, TAR packaging, Download Mode, Odin AP flashing, first boot and troubleshooting.

## ROM and files used

- Device: Samsung Galaxy A20s (SM-A207F/DS), 3 GB RAM / 32 GB storage
- Firmware baseline: Android 11, build `A207FXXS5CWF1`
- ROM: Pixel Experience Plus, Android 13 GSI
- GSI variant: ARM64 A/B, BG N Slim, VNDKLITE
- Odin: Odin3 v3.14.4

### Downloads

- [Direct Pixel Experience Plus GSI download](https://github.com/ChonDoit/treble_peplus_patches/releases/download/v20251228/PE-Plus_A13-arm64-bgN-slim-vndklite_20251228.img.xz)
- [Original GitHub release page](https://github.com/ChonDoit/treble_peplus_patches/releases/tag/v20251228)
- [A20s empty vbmeta image (avbnull.img)](https://drive.google.com/file/d/16xBFnIqcYZd8N0zqdhIk8kd_Bi-Lbxw6/view?usp=sharing) — download it and rename it to `vbmeta.img` before creating the Odin TAR.

**Verified archive SHA-256:**

```text
715da387895deec96e6e0a3fdd5d35198d87fba3e2080a20f5ee83c7d433e152
```

The vbmeta download is linked from the [Samsung Galaxy A20s GSI installation notes](https://github.com/phhusson/treble_experimentations/wiki/Samsung-Galaxy-A20s). Odin3 v3.14.4 was used, but the original Odin download URL was not recorded.

## Important

This is an unofficial, device-specific GSI installation record, not an official Samsung firmware update or an official Pixel Experience build for the A20s. Unlocking the bootloader and wiping data erase user data. Back up first, verify every file, and keep compatible stock firmware available for recovery. Do not relock the bootloader while using a custom GSI.

See [INSTALL.md](INSTALL.md) for the full procedure and references.