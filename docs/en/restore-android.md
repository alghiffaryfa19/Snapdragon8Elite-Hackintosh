# Restore Stock Single-Android Partition Layout (No EDL / 9008)

This guide explains how to safely restore a Xiaomi Pad 8 Pro (`piano`) that has custom multi-OS partitions (macOS / Linux / Windows / ESP, etc.) back to a **full-capacity stock single-Android partition layout** — without entering 9008 (EDL) mode and without re-downloading a multi-gigabyte stock fastboot ROM.

> [!CAUTION]
> **Read before proceeding**
> 1. Running `fastboot -w` during restoration will **erase all personal data in `userdata`**. Back up your photos, documents, chats, and other important files beforehand.
> 2. **Never blindly copy partition numbers from this guide or anyone else's example** — the number and indices of custom partitions vary per device. Always use the live output of `sgdisk -p /dev/sda` on your own device.
> 3. **NEVER delete, modify, or format stock partitions `1..33`, or critical partitions such as `super`, `persist`, `modemst*`, `fsg`, or `abl`.** Deleting them by mistake can wipe baseband/calibration data or prevent the device from booting.
> 4. Keep battery level **≥ 50%** before starting, and make sure you have a backup of your device's stock HyperOS `boot.img` (or confirm that the other `boot` slot still holds an unmodified stock HyperOS `boot`).

---

## Scope

- You previously created custom GPT partitions on a Xiaomi Pad 8 Pro to install macOS / Linux / Windows alongside Android, and want to cleanly return to the stock single-Android (HyperOS) partition layout.
- You want to avoid 9008 (EDL) and avoid re-downloading a full multi-GB stock fastboot package.
- Works with any custom partition count or order (only removes custom partitions added after `userdata`).

---

## Step 1: Boot into a Linux / Recovery Shell and Back Up the Current GPT

1. Boot into your tablet's **Linux environment** or a **Recovery terminal** with `sgdisk` support (via USB/serial or external keyboard, with root privileges).
2. Back up the current GPT partition table to a safe location (copying a backup to your host PC is strongly recommended):

   ```bash
   sudo sgdisk -b /tmp/gpt-backup-$(date +%Y%m%d-%H%M%S).bin /dev/sda
   ```

3. Print and record your device's exact partition table:

   ```bash
   sudo sgdisk -p /dev/sda
   ```

4. **Carefully record the following 4 details** from the output (you will use these exact values in Step 2):
   - The actual partition number of `userdata` (usually **`34`**, i.e. `/dev/sda34` — **always verify on your device**).
   - The **original Start sector** of `userdata`.
   - The **original Name** of `userdata` (usually `userdata`).
   - The **original Partition GUID code (Type GUID)** of `userdata` (check `Partition GUID code` with `sudo sgdisk -i <userdata_part_num> /dev/sda`).
   - All custom partition numbers added **after** `userdata` by you or an installer (such as macOS, ESP, Linux, Windows, etc.).

   ```bash
   # Replace 34 with the actual userdata partition number from your sgdisk -p output
   sudo sgdisk -i 34 /dev/sda
   ```

> [!WARNING]
> **Double-check safety boundary**: List all partition numbers you plan to delete and verify one by one that they are **all located after `userdata`**, and that none of them are named `super`, `persist`, `metadata`, `misc`, `boot_*`, `vendor_boot_*`, `init_boot_*`, `dtbo_*`, or any other stock partition. Only proceed once confirmed.

---

## Step 2: Delete Only Custom Partitions and Expand `userdata` to Disk End

The example below assumes your `userdata` partition is `34`, its original start sector is `<ORIG_START>`, its original type GUID is `<ORIG_TYPE_GUID>`, and `sgdisk -p /dev/sda` shows `35`, `36`, `37` as custom partitions. **Replace all values with the actual ones you recorded in Step 1.**

1. **Delete only the custom partitions after `userdata`** (do not touch `1..33`):

   ```bash
   # Example: delete only the custom multi-OS partition numbers confirmed on your device (adjust as needed)
   sudo sgdisk -d 37 /dev/sda
   sudo sgdisk -d 36 /dev/sda
   sudo sgdisk -d 35 /dev/sda
   ```

2. **Preserve the original start sector, `userdata` name, and original type GUID, and expand it to the end of the disk (`0`)**:

   ```bash
   # Rebuild only the userdata entry: keep <ORIG_START>, and use 0 as the end sector to claim all remaining space
   sudo sgdisk -d 34 /dev/sda
   sudo sgdisk -n 34:<ORIG_START>:0 /dev/sda
   sudo sgdisk -c 34:userdata /dev/sda
   sudo sgdisk -t 34:<ORIG_TYPE_GUID> /dev/sda
   ```

   > Note: Whether `sgdisk -i 34 /dev/sda` shows a 4-character short type code (e.g. `0700` or `8300`) or a full GUID (e.g. `XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX`), `-t 34:<ORIG_TYPE_GUID>` accepts the full GUID directly. Passing the full `Partition GUID code` is recommended so the entry matches the stock partition table byte-for-byte.

3. **Verify GPT integrity and partition boundaries**:

   ```bash
   sudo sgdisk -v /dev/sda
   sudo sgdisk -p /dev/sda
   ```

   Confirm all of the following before rebooting:
   - `sgdisk -v` reports no errors (`No problems found`).
   - Partitions `1..33` and `super` are completely identical to Step 1.
   - `userdata` has the exact same **start sector, partition name, and type GUID** as in Step 1, and its end sector extends to the end of available disk space.
   - No leftover custom partitions remain.

   If anything looks wrong, immediately restore the GPT backup from Step 1:

   ```bash
   sudo sgdisk -l /tmp/gpt-backup-YYYYMMDD-HHMMSS.bin /dev/sda
   ```

---

## Step 3: Switch Back to Stock Android `boot` and Rebuild Full-Capacity `userdata`

1. Reboot the tablet into **Fastboot mode** (power off, then hold **Volume Down + Power**).
2. Check the current active slot:

   ```bash
   fastboot getvar current-slot
   ```

3. **Restore the stock HyperOS `boot` image** (choose one):
   - **Option A (the other slot still has an unmodified stock HyperOS `boot`)**: switch to the stock slot (use the actual slot `a` or `b`):

     ```bash
     fastboot set_active a   # or b
     ```

   - **Option B (the current slot needs your backed-up stock `boot.img` flashed back)**:

     ```bash
     fastboot flash boot /path/to/stock-boot.img
     ```

   > If you previously modified `vendor_boot`, `init_boot`, or `dtbo`, flash back your device's corresponding stock backups as well.

4. **Run `fastboot -w` to rebuild and format full-capacity encrypted `userdata`**:

   ```bash
   fastboot -w
   ```

5. Reboot into stock HyperOS:

   ```bash
   fastboot reboot
   ```

   The first boot will re-initialize and encrypt `userdata` (taking about 1–3 minutes, which is normal). Once at the home screen, open **Settings → My device → Storage** to confirm full stock storage capacity has been restored.

---

## Troubleshooting

| Symptom | Cause & Fix |
| --- | --- |
| `sgdisk -n` reports a start sector conflict or cannot allocate | Custom partitions still exist after `userdata`, or the start sector was mistyped. Re-run `sgdisk -p /dev/sda`, remove all partitions after `userdata`, and restore the backup with `sgdisk -l` if needed. |
| Storage capacity still looks too small after `fastboot -w` | Check `sgdisk -p /dev/sda` to verify `userdata`'s end sector was expanded to disk end with `0`. If not, repeat Step 2 and run `fastboot -w` again. |
| Reboot gets stuck at Bootloader / multi-boot menu | The active slot's `boot` image is still a dual-boot image. Return to Fastboot and switch to the stock slot or flash your backed-up stock `boot.img`. |
| Stock HyperOS reports data corruption and asks for a factory reset | `userdata` was not cleanly reformatted/rebuilt. Run `fastboot -w` again in Fastboot (or select **Wipe All Data** in stock Recovery). |
