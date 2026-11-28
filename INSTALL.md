# How to Install Pixel Experience Plus on Samsung Galaxy A20s Using Odin

This guide documents the Odin method used for the Galaxy A20s (SM-A207F/DS) with the Pixel Experience Plus Android 13 GSI.

> **Important:** This is an advanced, unofficial GSI installation. It can erase all data and may leave the phone unable to boot if the wrong image or partition package is used. Back up first and make sure you have the correct stock firmware available to recover the phone. Do not use this guide on another model without checking compatibility.

## Tested setup

| Item | Used |
|---|---|
| Phone | Samsung Galaxy A20s SM-A207F/DS |
| Memory / storage | 3 GB RAM / 32 GB storage |
| Firmware baseline | Android 11, build A207FXXS5CWF1 |
| ROM | Pixel Experience Plus, Android 13 GSI |
| GSI variant | ARM64 A/B, BG N Slim, VNDKLITE |
| Archive | PE-Plus_A13-arm64-bgN-slim-vndklite_20251228.img.xz |
| Flashing tool | Odin3 v3.14.4 |
| Odin slot | AP |

Compatibility is specific to the tested model and firmware. The A20s community device notes recommend an Android 11 base and an ARM64 A/B GSI. See the references below.

## Downloads

1. **Pixel Experience Plus GSI:** [Download the exact archive](https://github.com/ChonDoit/treble_peplus_patches/releases/download/v20251228/PE-Plus_A13-arm64-bgN-slim-vndklite_20251228.img.xz)
2. **Release page:** [PE-Plus release v20251228](https://github.com/ChonDoit/treble_peplus_patches/releases/tag/v20251228)
3. **Empty vbmeta image for the A20s:** [Download avbnull.img from the A20s GSI guide (Google Drive)](https://drive.google.com/file/d/16xBFnIqcYZd8N0zqdhIk8kd_Bi-Lbxw6/view?usp=sharing). After downloading, rename the file to exactly `vbmeta.img` for the Odin TAR package. The A20s guide identifies this as the empty vbmeta image used to disable secure-boot verification.
4. **Odin:** Odin3 v3.14.4 was used. The original download URL was not saved, so obtain Odin from a source you trust.

SHA-256 of the downloaded GSI archive:

```
715da387895deec96e6e0a3fdd5d35198d87fba3e2080a20f5ee83c7d433e152
```

## Before you begin

- Back up photos, files, contacts, messages and app data. Bootloader unlocking and factory resets erase data.
- Charge the phone sufficiently and use a reliable USB data cable.
- Install Samsung USB drivers on Windows.
- Confirm the model under **Settings → About phone**. This guide records the SM-A207F/DS.
- Confirm Android 11 firmware is installed. The firmware build used in this setup was `A207FXXS5CWF1`.
- Keep a suitable stock firmware package available in case you need to restore the phone.
- Do not relock the bootloader while a custom GSI is installed.

## Step 1 — Enable Developer options and OEM unlocking

1. Boot Android normally and connect to the internet.
2. Open **Settings → About phone → Software information**.
3. Tap **Build number** seven times.
4. Return to Settings and open **Developer options**.
5. Enable **OEM unlocking**. Enable USB debugging too if you intend to use ADB.

If OEM unlocking is unavailable, stop and resolve the device/firmware eligibility issue before proceeding.

## Step 2 — Unlock the bootloader

1. Power the phone off.
2. Hold **Volume Up + Volume Down** while connecting the USB cable to the PC.
3. When the Download Mode warning/unlock screen appears, follow the on-screen instructions.
4. Use the displayed Volume Up confirmation to unlock the bootloader.
5. Confirm the unlock. The phone will wipe its data and restart.
6. Complete Android setup and reconnect to the internet.

Unlocking the bootloader is destructive. Make sure your backup is complete before confirming.

## Step 3 — Download the ROM

Download this exact file:

[`PE-Plus_A13-arm64-bgN-slim-vndklite_20251228.img.xz`](https://github.com/ChonDoit/treble_peplus_patches/releases/download/v20251228/PE-Plus_A13-arm64-bgN-slim-vndklite_20251228.img.xz)

Do not flash the compressed `.xz` file directly in Odin.

## Step 4 — Extract and rename the system image

1. Extract the `.xz` archive using 7-Zip or another archive utility.
2. Locate the extracted Android system image (`.img`).
3. Rename that extracted image to exactly:

```
system.img.ext4
```

4. Check that Windows has not hidden the extension and produced a name such as `system.img.ext4.img`.
5. Keep the original downloaded archive until the phone boots successfully.

## Step 5 — Download and prepare vbmeta

1. Download the A20s empty vbmeta image: [avbnull.img (Google Drive)](https://drive.google.com/file/d/16xBFnIqcYZd8N0zqdhIk8kd_Bi-Lbxw6/view?usp=sharing).
2. Rename the downloaded file from `avbnull.img` to exactly:

```
vbmeta.img
```

3. Do not use a random vbmeta image from another phone. This download is linked from the Samsung Galaxy A20s GSI installation notes.

## Step 6 — Create the Odin TAR package

Create a folder named `A20s_GSI` containing exactly these two files at its top level:

```
A20s_GSI/
├── system.img.ext4
└── vbmeta.img
```

Create a TAR archive containing the two files themselves, not the parent folder. If you have a terminal with `tar`, open it inside `A20s_GSI` and run:

```bash
tar -cvf A20s_PixelExperience.tar system.img.ext4 vbmeta.img
```

If using 7-Zip, select both files, add them to an archive, choose **tar** as the archive format, and name it `A20s_PixelExperience.tar`. Do not create a ZIP file and do not put the files inside an extra nested folder.

Before continuing, inspect the TAR and confirm it contains:
- `system.img.ext4`
- `vbmeta.img`

## Step 7 — Enter Download Mode

1. Power the phone off completely.
2. Hold **Volume Up + Volume Down** while connecting the USB cable to the PC.
3. Follow the on-screen prompt to enter Download Mode.
4. Leave the phone connected.

The A20s uses the volume-key-and-USB method; follow the actual screen prompts rather than instructions for older Samsung phones with a physical Home key.

## Step 8 — Flash the TAR with Odin

1. Run **Odin3 v3.14.4** on the Windows PC.
2. Wait for Odin to detect the phone. The ID:COM area should show a connected device.
3. Click **AP**.
4. Select `A20s_PixelExperience.tar`.
5. Confirm that this is the TAR containing both `system.img.ext4` and `vbmeta.img`.
6. Leave BL, CP and CSC empty.
7. Keep **Re-Partition** unchecked. Do not load a PIT file.
8. Start the flash.
9. Wait until Odin reports **PASS**. Do not unplug the phone or interrupt the PC while flashing.

If Odin reports FAIL, stop and read the Odin log. Do not keep retrying with different partition files at random.

## Step 9 — Wipe data and boot the new system

1. After flashing, allow the phone to restart.
2. If Android does not start and the phone enters Recovery, use the recovery menu to perform the factory data reset required for the new GSI, then choose **Reboot system now**.
3. If the device is already in Android setup, continue through the setup wizard.
4. The first boot can take longer than a normal restart. Give it time before deciding that it is stuck.
5. Once setup finishes, open **Settings → About phone** and confirm that Android 13 is shown.

The A20s community GSI instructions also describe performing a factory reset/cache wipe in recovery before flashing. If you are repeating this process from a clean stock installation, follow the current device-specific instructions and ensure all important data is backed up before wiping.

## Troubleshooting

### Odin does not detect the phone
- Try another USB data cable and a direct USB port on the PC.
- Install or reinstall Samsung USB drivers.
- Close other Samsung phone-management software that may be using the connection.

### Odin reports FAIL
- Save or photograph the Odin log.
- Check that the TAR is valid and contains the two files at its root.
- Confirm the system image was extracted from the correct archive.
- Do not enable Re-Partition or add a PIT file.

### The phone boot-loops or returns to Recovery
- Recheck the exact model and Android 11 firmware base.
- Confirm that the GSI is the ARM64 A/B VNDKLITE build listed above.
- Check the system image filename and TAR contents.
- Confirm that the vbmeta file is the A20s empty image linked above and renamed to `vbmeta.img`.
- If the phone remains unbootable, restore the correct stock firmware for the exact model and binary level.

### The phone starts but a feature does not work
GSI compatibility is not identical to stock firmware. Hardware and software features can vary by GSI build. Test calls, mobile data, Wi-Fi, Bluetooth, camera, audio, GPS and fingerprint after setup.

## References

- [TrebleDroid — Samsung Galaxy A20s GSI installation notes](https://github.com/trebleDroid/treble_experimentations/wiki/Samsung-Galaxy-A20s)
- [Original A20s GSI instructions and avbnull.img download source](https://github.com/phhusson/treble_experimentations/wiki/Samsung-Galaxy-A20s)
- [Pixel Experience Plus release used](https://github.com/ChonDoit/treble_peplus_patches/releases/tag/v20251228)

This is an unofficial community GSI procedure, not an official Samsung firmware installation or an official Pixel Experience build for the Galaxy A20s.
