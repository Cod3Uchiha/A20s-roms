# Samsung Galaxy A20s — Pixel Experience Plus (Odin)

This documents the installation that was completed on a Samsung Galaxy A20s using an ARM64 GSI and Odin.

## Device and ROM used

- Device: Samsung Galaxy A20s (SM-A207F/DS)
- RAM/storage: 3 GB / 32 GB
- Firmware baseline discussed during setup: Android 11, build `A207FXXS5CWF1`
- ROM: Pixel Experience Plus
- Android version: 13
- Package: `PE-Plus_A13-arm64-bgN-slim-vndklite_20251228.img.xz`
- GSI type: ARM64 A/B, BG N Slim, VNDKLITE
- Flashing method: Odin on a Windows PC, through the AP slot
- Odin version used: Odin3 v3.14.4

## Download links

| File / tool | Download |
|---|---|
| Pixel Experience Plus GSI archive | [Download PE-Plus A13 ARM64 BG N Slim VNDKLITE (28 Dec 2025)](https://github.com/ChonDoit/treble_peplus_patches/releases/download/v20251228/PE-Plus_A13-arm64-bgN-slim-vndklite_20251228.img.xz) |
| Pixel Experience Plus release page | [View all release assets](https://github.com/ChonDoit/treble_peplus_patches/releases/tag/v20251228) |

**Verified archive SHA-256:**

```text
715da387895deec96e6e0a3fdd5d35198d87fba3e2080a20f5ee83c7d433e152
```

The installation also used `vbmeta.img` and Odin3 v3.14.4. Their original download URLs were not recorded in the installation conversation, so no unverified download links are supplied for those files.

> This is a record of the successful setup described by the repository owner. GSI compatibility can vary by exact A20s model, firmware and Odin version. Back up personal data first. Unlocking the bootloader and formatting data erase user data.

## Installation

### Step 1 — Prepare the phone

1. Confirm that the phone is a Galaxy A20s supported by this guide (the tested device was SM-A207F/DS).
2. Back up photos, files and anything important.
3. Make sure the phone is on the Android 11 firmware baseline used for this installation.
4. Connect the phone to the internet.
5. Open **Settings → About phone → Software information** and tap **Build number** seven times to enable Developer options.
6. Open **Settings → Developer options** and enable **OEM unlocking**.
7. Also enable USB debugging if you plan to use ADB.

### Step 2 — Unlock the bootloader

1. Power the phone off.
2. Hold **Volume Up + Volume Down** while connecting the phone to the PC with a USB cable to enter Download Mode.
3. Follow the on-screen bootloader-unlock prompt. On the unlock screen, use the indicated Volume Up confirmation.
4. Confirm the unlock. The phone performs a factory reset.
5. Complete the initial setup and reconnect to the internet.
6. Check Developer options again and confirm OEM unlocking is still available/unlocked.

**Warning:** Bootloader unlocking wipes the phone. Do not relock the bootloader while running this custom system.

### Step 3 — Download the Pixel Experience Plus GSI

Download the exact archive from the [direct GitHub release asset](https://github.com/ChonDoit/treble_peplus_patches/releases/download/v20251228/PE-Plus_A13-arm64-bgN-slim-vndklite_20251228.img.xz).

Filename:

```text
PE-Plus_A13-arm64-bgN-slim-vndklite_20251228.img.xz
```

The archive is compressed. It must be extracted before flashing; do not give the `.xz` archive directly to Odin.

### Step 4 — Extract and rename the system image

1. Extract the `.img.xz` archive using a suitable archive tool (for example, 7-Zip).
2. Confirm that the extracted file is a disk image ending in `.img`.
3. Rename that extracted image to exactly:

```text
system.img.ext4
```

4. Make sure the name does not accidentally become `system.img.ext4.img` and that Windows is not hiding an extra file extension.

### Step 5 — Prepare vbmeta

1. Use the empty `vbmeta.img` file prepared for this installation.
2. Name it exactly:

```text
vbmeta.img
```

The original download URL for this file was not captured, so verify its provenance before reusing it. Do not substitute a random vbmeta image from another phone or firmware. The system image and vbmeta image must both be included in the Odin package.

### Step 6 — Arrange the Odin package files

Create a working folder with these two files at its top level:

```text
A20s_GSI/
├── system.img.ext4
└── vbmeta.img
```

Create a TAR archive containing those two files (not the parent folder):

```bash
tar -cvf A20s_PixelExperience.tar system.img.ext4 vbmeta.img
```

Run that command from inside the `A20s_GSI` folder. The resulting TAR should contain `system.img.ext4` and `vbmeta.img` directly, without an extra enclosing directory.

### Step 7 — Boot into Download Mode

1. Power the Galaxy A20s off.
2. Hold **Volume Up + Volume Down** while plugging the USB cable into the PC.
3. When the Download Mode warning screen appears, follow the on-screen instruction to continue.
4. Keep the phone connected to the PC.

### Step 8 — Flash with Odin

1. Open Odin3 v3.14.4 on the PC.
2. Wait for Odin to detect the phone; the ID:COM area should indicate a connected device.
3. Select the **AP** button.
4. Choose `A20s_PixelExperience.tar`.
5. Check that the selected file is the TAR containing both `system.img.ext4` and `vbmeta.img`.
6. Leave the other partition slots empty. Do not load the GSI into BL, CP or CSC.
7. Do not enable **Re-Partition** or load a PIT file.
8. Start the flash and wait for Odin to finish and report **PASS**. Do not disconnect the cable or interrupt the process.

### Step 9 — First boot

1. Allow the phone to reboot after Odin reports PASS.
2. If the device opens Recovery instead of Android, use the recovery menu to perform the required factory reset/data wipe for the new system, then choose **Reboot system now**.
3. Allow extra time for the first boot. A first boot can take considerably longer than a normal restart.
4. Complete the Pixel Experience setup wizard.
5. Open **Settings → About phone** and verify that Android 13 is installed.

## Troubleshooting and important notes

- **Odin does not detect the phone:** Try a data-capable USB cable, another USB port and the correct Samsung USB drivers.
- **Odin fails:** Do not keep retrying blindly. Record the Odin log and error, check the TAR contents and verify the image files before another attempt.
- **Boot loop or failure to start:** Confirm the correct A20s model, Android 11 firmware baseline, ARM64 A/B GSI variant, image filename and empty vbmeta. A different GSI variant may behave differently.
- **Image filename:** The flashable system file is `system.img.ext4`, not the compressed `.xz` archive and not a double-extension filename.
- **Folder layout:** The two image files belong at the root of the TAR archive, not inside an additional nested folder.
- **Do not relock the bootloader** while using this GSI.
- This is a device-specific community GSI installation, not an official Samsung firmware update or an official Pixel Experience build for the A20s.

## References

- [Galaxy A20s device information and flashing notes](https://github.com/GalaxyA20s)
- [TrebleDroid Galaxy A20s installation notes](https://github.com/trebleDroid/treble_experimentations/wiki/Samsung-Galaxy-A20s)
