# Troubleshooting

Common failure modes encountered on real Xiaomi Pad 8 Pro hardware running macOS 27. Use the quick triage table below to locate your symptom, then jump to the matching section.

## Quick Triage

| Symptom | First command to run | Section |
| --- | --- | --- |
| Stuck at Apple progress bar, `WindowServer` crashes every 30 s, log shows `PianoA830: ... FW bad` | `grep -i 'FW bad' <boot-log>` | [1. GPU firmware verification failure](#1-stuck-at-apple-progress-bar--pianoa830-s051-gpu-firmware-verification-failure-fw-bad--0xe00002ca) |
| Stuck at progress bar after updating image in persistent mode; `PianoA830` is active but logs `Metal device initially absent.` | `ioreg -rn PianoA830`; `codesign -dvvv /Library/GPUBundles/NativeAdrenoMetalV2.bundle` | [2. Stale on-disk bundle vs. new trustcache mismatch](#2-stuck-at-progress-bar-after-updating-image-in-persistent-mode-data-persist2--stale-on-disk-nativeadrenometalv2bundle-vs-new-trustcache-cdhash) |
| KC link error: `kc_reloc.Unresolvable _gIOPlatformRootUnmountActionKey` | `grep -n AppleSEPManager ARMPlatformStandIn.json` | [3. KC link error `_gIOPlatformRootUnmountActionKey`](#3-kc-link-error-kc_relocunresolvable-_gioplatformrootunmountactionkey) |
| KC link error: unresolved `_native_ufs_store_write_tracked` / `_native_ufs_store_write_cached` | `head -20 configs/k27-native-kexts.txt` | [4. Unresolved `_native_ufs_store_write_*` symbols](#4-kc-link-error-unresolved-_native_ufs_store_write_tracked--_native_ufs_store_write_cached) |
| `check_store_size` refuses to pack image / wrong RAM size on different RAM or partition names | `grep -n DARWIN_WINDOW_MAX tooling/adt/check-ram-window.py` | [5. `check_store_size` rejection / RAM size mismatch](#5-check_store_size-refuses-to-pack-or-wrong-ram-size-on-different-ram-121624-gb-or-partition-names) |
| Running `python3` / `clang` / `swift` hangs in the tablet macOS debug shell | `which python3 clang swift`; `ls -l /usr/bin/python3` | [6. Debug shell hangs on `python3`/`clang`/`swift`](#6-tablet-macos-debug-shell-hangs-on-python3--clang--swift) |
| Dirty seed / non-reproducible build | `sha256sum out/inputs/scratch-data.img` | [7. Mixed host environment causing dirty seed](#7-mixed-host-environment-causing-dirty-seed--non-reproducible-builds) |
| USB debug serial & network quick diagnostics | `uptime`; `ifconfig` (on `PIANODBG3`) | [8. USB debug serial & network cheatsheet](#8-usb-debug-serial--network-quick-diagnostics-pianodbg1--pianodbg3--pianodbg5--ssh) |
| Missing Camera / AirDrop / NPU after upgrade, 4-OS menu missing keyboard/logo, dead physical buttons, or optional Face ID setup | `ioreg -r -c PianoInput`; inspect `/boot/efi/EFI/UniXNU/unixnu.toml` | [9. `v0.7.5` Common Build & Upgrade Pitfalls](#9-v075-common-build--upgrade-pitfalls) |

---

## 1. Stuck at Apple Progress Bar — `PianoA830` S0.51 GPU Firmware Verification Failure (`FW bad` / `0xe00002ca`)

**Symptom**

Kernel, Wi-Fi, and USB serial all come up normally, but the screen stalls on the Apple progress bar. `WindowServer` crashes every 30 seconds in `__WSSystemCanCompositeWithMetal_block_invoke` with `No suitable Metal devices present after 30 seconds.`, and the boot log contains:

```text
PianoA830: row0 GPU S0.51 INPUTS FAIL E00002CA ... row1 ... FW bad
```

**Root Cause**

Upstream `piano-gpu-firmware.json` pins HyperOS OS3.0.303 firmware hashes (e.g., `gen80000_sqe.fw` at 111,476 bytes), whereas OS4.0.5 ships updated firmware blobs (e.g., 111,892 bytes). `stage-piano-gpu-firmware.py` wrote `gen/PianoGpuFirmwarePins.h` before failing the hash check; if a subsequent build skips staging, `PianoA830Board.o` checks OS4.0.5 blobs against OS3.0.303 SHA-256 pins and firmware validation fails.

**Diagnostic Command**

```bash
sha256sum out/native-kexts/PianoA830/firmware/* \
          gen/PianoA830Firmware.c gen/PianoGpuFirmwarePins.h
```

**Fix**

Verify that all 4 firmware blobs (`GMU`, `SQE`, `AQE`, `ZAP`) match in exact byte size and SHA-256 across `drivers/PianoA830/firmware/`, `gen/PianoA830Firmware.c`, and `gen/PianoGpuFirmwarePins.h`, then rebuild `PianoA830` and relink the KC. The proper fix is to run `tooling/metal/stage-piano-gpu-firmware.py --auto-pins` against your own extracted firmware blobs so it generates matching `Pins.h` + `Firmware.c` (works for both OS3.0.303 and OS4.0.5), and verify it passes the firmware-pin gate in `tools/check-kc-gates.py`. Never commit extracted proprietary firmware blobs to the repository.

## 2. Stuck at Progress Bar After Updating Image in Persistent Mode (`data-persist=2`) — Stale On-Disk `NativeAdrenoMetalV2.bundle` vs. New `trustcache` CDHash

**Symptom**

`PianoA830` shows `registered, matched, active` in `ioreg`, but `WindowServer` logs `Metal device initially absent.` and aborts every 30 seconds.

**Root Cause**

`data-persist=2` mounts your persistent Data volume and does not overwrite `/Library/GPUBundles/NativeAdrenoMetalV2.bundle` from `scratch-data.img`. If the new image's `trustcache` only contains the new bundle's CDHash, AMFI refuses to load the older bundle on disk.

**Diagnostic Commands**

```bash
ioreg -rn PianoA830
codesign -dvvv /Library/GPUBundles/NativeAdrenoMetalV2.bundle
```

**Fix**

Over the `PIANODBG3` root shell or SSH: back up `/Library/GPUBundles/NativeAdrenoMetalV2.bundle`, deploy the `NativeAdrenoMetalV2` binary, `Info.plist`, and `Contents/Resources/NativeAdrenoMetalV2.publish` matching the new `trustcache`, verify that `codesign -dvvv` reports the CDHash in the new `trustcache`, and run:

```bash
launchctl kickstart -kp system/com.apple.WindowServer
```

Note: after repeated crashes, `launchd` applies exponential backoff (`minimum runtime`), so the restart may take a moment.

## 3. KC Link Error: `kc_reloc.Unresolvable _gIOPlatformRootUnmountActionKey`

**Symptom**

KC linking fails with `kc_reloc.Unresolvable _gIOPlatformRootUnmountActionKey`.

**Root Cause**

`ARMPlatformStandIn.json` is missing `com.apple.driver.AppleSEPManager` in `stands_in_for`, or `objects.json` is missing the corresponding stand-in object.

**Diagnostic Commands**

```bash
grep -n AppleSEPManager ARMPlatformStandIn.json
grep -n AppleSEPManager objects.json
```

**Fix**

Restore `AppleSEPManager` in `stands_in_for`, verify all stand-in object entries are present, and relink. Run `tools/check-kc-gates.py` before linking — it catches missing keep-set closure before the link step.

## 4. KC Link Error: Unresolved `_native_ufs_store_write_tracked` / `_native_ufs_store_write_cached`

**Symptom**

KC linking fails with unresolved `_native_ufs_store_write_tracked` / `_native_ufs_store_write_cached`.

**Root Cause**

Kext descriptors were passed via alphabetical glob instead of the order in `configs/k27-native-kexts.txt` (`NativeUfs` must precede `NativeRamBlock`), or `NativeRamBlock.o` / `NativeUfs.o` symbols do not match.

**Diagnostic Commands**

```bash
head -20 configs/k27-native-kexts.txt
nm NativeRamBlock.o | grep native_ufs_store_write
nm NativeUfs.o | grep native_ufs_store_write
```

**Fix**

Pass kext descriptors strictly in `configs/k27-native-kexts.txt` order, ensure symbol ABI parity between `NativeRamBlock` and `NativeUfs`, and do not run `build-native-ufs.sh` without the required platform kits.

## 5. `check_store_size` Refuses to Pack or Wrong RAM Size on Different RAM (12/16/24 GB) or Partition Names

**Symptom**

On a 12 / 16 GB device or a different partition naming scheme, `check_store_size` refuses to pack the image, or the reported RAM capacity is unexpected.

**Root Cause**

A hardcoded `DARWIN_WINDOW_MAX` or hardcoded partition name (such as `linux_root`) breaks on 24 GB / 1 TB devices or non-default `macos` partition labels.

**Diagnostic Command**

```bash
grep -n DARWIN_WINDOW_MAX tooling/adt/check-ram-window.py
```

**Fix**

Adapt to the memory window table in the [Installation Guide](install.md) (12 GB → 9 GiB, 16 GB → 13 GiB, 24 GB → 21 GiB); compute `data-store-lba` dynamically from the actual end LBA of the GPT `macos` partition rather than hardcoding device-specific numbers; never touch reserved OS partitions (such as `windows`).

## 6. Tablet macOS Debug Shell Hangs on `python3` / `clang` / `swift`

**Symptom**

Running `python3`, `clang`, or `swift` in the tablet macOS debug shell hangs or becomes unresponsive.

**Root Cause**

`/usr/bin/python3` and friends are Xcode Command Line Tools (CLT) stub shims that hang or prompt for interactive installation when CLT is not installed.

**Diagnostic Commands**

```bash
which python3 clang swift
ls -l /usr/bin/python3
```

**Fix**

Use built-in tools instead: `/usr/bin/perl`, `sh`, `ioreg`, `dmesg`, `codesign`. Always wrap `log show` in a timeout:

```bash
perl -e 'alarm 12; exec @ARGV' log show --last 10m
```

When writing to the `PIANODBG3` USB serial port, pace output in small chunks (≤ 24–32 bytes per chunk with 15–25 ms delay) to avoid CDC FIFO drops.

## 7. Mixed Host Environment Causing Dirty Seed / Non-Reproducible Builds

**Symptom**

The seed becomes dirty, and identical inputs produce different build outputs across machines.

**Root Cause**

Mixing legacy macOS staging scripts or manually mounting/editing images on a macOS host instead of building uniformly in the pure-Linux build environment (`make-k273-data-seed-linux.sh` + `stage.py`).

**Diagnostic Command**

```bash
sha256sum out/inputs/scratch-data.img
```

**Fix**

Run all compilation, signing, trustcache generation, and RAM image packing inside the Linux aarch64 build environment (or the builder container once ready); the host PC should only pull the final artifacts and verify their SHA-256 digests.

## 8. USB Debug Serial & Network Quick Diagnostics (`PIANODBG1` / `PIANODBG3` / `PIANODBG5` & SSH)

**Symptom**

Unclear which debug channel to use, or a saved SSH IP address times out.

**Channel Reference**

| Channel | Purpose |
| --- | --- |
| `PIANODBG1` | Console log |
| `PIANODBG3` | Root shell (run commands, check `ifconfig`) |
| `PIANODBG5` | HID / input debugging |

DHCP can reassign IPs: if a saved SSH address times out, run `ifconfig` on `PIANODBG3` first to get the current address.

**Safe 5-Line Diagnostic Checklist**

```bash
uptime
ioreg -rn PianoA830
codesign -dvvv /Library/GPUBundles/NativeAdrenoMetalV2.bundle
ls -lt ~/Library/Logs/DiagnosticReports/WindowServer-*.ips | head -3
perl -e 'alarm 12; exec @ARGV' log show --last 10m
```

## 9. `v0.7.5` Common Build & Upgrade Pitfalls

The 6 most commonly missed steps during community builds and upgrades — see the root [README.en.md](../../README.en.md) for full context.

1. **Always run `apply-update.sh` on cross-version upgrades (skipping it causes userland mismatch or progress-bar stalls)**
   - Replacing only the kernel or bootloader does not update userland components (1080p30 camera extension, AirDrop Bluetooth patch, NPU daemon, updated Metal V2, and removal of obsolete components).
   - Inside your currently working macOS first, run:

     ```bash
     tar -xf userland-update.tar
     sudo sh apply-update.sh
     ```

   - Then reboot into the new image or update the ESP boot payload.

2. **AirDrop not working**
   - You must supply valid personal 3-codes at build time (`--serial` / `--mlb` / `--rom`, with `ROM` aligned to the real Wi-Fi/BT adapter identity; the repository never ships 3-codes).
   - Complete the `parity` step in `build-all-linux.sh` (extracts and re-signs `bluetoothd` + updates TrustCache), then run `sudo sh apply-update.sh` inside macOS and reboot.

3. **Hexagon NPU (Live Text / Copy Subject) not bundled or unavailable**
   - `build-all-linux.sh` only builds and bundles `piano-npud` and the Hexagon DSP runtime when the build host has both a `clang` supporting `--target=hexagon` **and** a `dsp` partition dump extracted from your own tablet (`extract_dsp_ext4.py` / `PIANO_DSP_IMG` / `PIANO_DSP_DIR`). If Hexagon `clang` is missing, the script skips NPU automatically without failing.

4. **Offline 4-OS Multi-Boot (Silk 60 FPS), Magnetic Keyboard & Boot Logo**
   - `build-all-linux.sh` produces a temporary RAM image by default. To boot directly into the 4-entry menu (`macOS / HyperOS / Linux / Fastboot`) without a PC:
     1. Run `tooling/switch/pack-selector.py` to combine your stock Android `boot.img` + `firmware/selector` + the new `PIANO.fd` into a dual-boot `boot.img`, and flash it to your active `boot` slot;
     2. Under Linux, mount the FAT32 ESP (e.g., `/boot/efi`) and run `tooling/linux/deploy-esp-multiboot.py` to write `EFI/UniXNU/` (auto-detects `adopted` memory mode, `--data-store-lba`, `--linux-kernel` / `--linux-dtb`, and automatically includes magnetic keyboard firmware `/lib/firmware/nanosic/piano/MCU_Upgrade.bin`; use `--logo-bmp` for a custom boot logo, which sets `logo = true` automatically).
   - When upgrading the kernel or ADT, `deploy-esp-multiboot.py` performs a bidirectional consistency check between `kernel.macho.gpuaddon` and ADT `/chosen/memory-map/GpuAddon` to prevent stale files from causing boot failures.

5. **Tablet Physical Buttons (Power / Volume+ / Volume-) Unresponsive**
   - `v0.7.5` includes `piano-input=1` by default in `configs/profiles/piano-120hz-v2.toml`; re-running `deploy-esp-multiboot.py` preserves it in the `macos` `args` line of `unixnu.toml` (total length `< 1008 B` under split-ADT).
   - Users upgrading from older builds can mount the ESP under Linux and confirm that the `macos` `args` line in `/boot/efi/EFI/UniXNU/unixnu.toml` contains `piano-input=1` and stays `< 1024 B`; after booting macOS, verify with `ioreg -r -c PianoInput`.

6. **Optional Face ID (Standalone GPL-3.0 Repo `RecognizeMe-piano`)**
   - **Recommended: Zero-Compile One-Click Install (2 steps)**

     Download the prebuilt packages from the official release page [RecognizeMe-piano v0.7.5 Release](https://github.com/mccding/RecognizeMe-piano/releases/tag/v0.7.5):

     1. **Face ID Core (required, GPL-3.0 open source)**: download **`RecognizeMe-piano-v0.7.5-arm64.zip`** → unzip and double-click **`install.command`** (enter your login password once) → when prompted, grant **Camera** and **Accessibility** permissions in **System Settings → Privacy & Security** → open **System Settings → Face ID** and enroll your face to unlock from the lock screen.
     2. **Custom Dynamic Island Unlock Animation (optional, standalone closed-source prebuilt add-on)**: download **`PianoIslandFaceID-v0.7.5-arm64e.zip`** → unzip and double-click **`install.command`** → **no reboot and no ESP changes required**, takes effect on the lock screen immediately (skipping it uses RecognizeMe's built-in animation; double-click **`uninstall.command`** to revert).

   - **Build from Source with Xcode (optional, for developers)**

     Clone the repository with submodules and Git LFS weights, build the `RecognizeMe` and `RecognizeMeSettings` schemes, ad-hoc sign, and install to `/Applications/RecognizeMe.app` and `/Library/PreferencePanes/RecognizeMe.prefPane`:

     ```bash
     git clone --recurse-submodules -b feat/piano-camera-native-ui https://github.com/mccding/RecognizeMe-piano.git
     cd RecognizeMe-piano && git lfs pull && git submodule foreach git lfs pull
     xcodebuild -project RecognizeMe.xcodeproj -scheme RecognizeMe -configuration Release -arch arm64 -derivedDataPath build CODE_SIGN_IDENTITY="-" CODE_SIGN_REQUIRED=NO CODE_SIGNING_ALLOWED=YES ENABLE_HARDENED_RUNTIME=NO ENABLE_ENHANCED_SECURITY=NO AD_HOC_CODE_SIGNING_ALLOWED=YES build
     xcodebuild -project RecognizeMe.xcodeproj -scheme RecognizeMeSettings -configuration Release -arch arm64 -derivedDataPath build CODE_SIGN_IDENTITY="-" CODE_SIGN_REQUIRED=NO CODE_SIGNING_ALLOWED=YES ENABLE_HARDENED_RUNTIME=NO ENABLE_ENHANCED_SECURITY=NO AD_HOC_CODE_SIGNING_ALLOWED=YES build
     ```

     Grant **Camera** and **Accessibility** permissions in **System Settings → Privacy & Security**, configure `~/Library/LaunchAgents/ryo.RecognizeMe.agent.plist` (`--background`), then open **System Settings → Face ID** to enroll your face.

---

Still stuck? Collect logs using the table above and open a feedback issue on [GitHub Issues](https://github.com/mccding/Snapdragon8Elite-Hackintosh/issues) using the template (include your RAM tier, stock ROM version, and image SHA-256).
