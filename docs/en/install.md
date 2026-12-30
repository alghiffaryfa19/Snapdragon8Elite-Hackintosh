# Xiaomi Pad 8 Pro Installation Guide

This guide is for everyone: prepare inputs from scratch, generate a unique per-device identity, auto-select the right memory variant, and boot macOS 27 with zero disk writes. Uses `fastboot boot` only — no partitions are flashed.

> [!WARNING]
> - **Unlock the bootloader first**: Unlocking Xiaomi's bootloader wipes all data on the device — back up everything beforehand. Bootloader unlocking is an official Xiaomi process unrelated to this project.
> - **Use `fastboot boot` only**: Never `fastboot flash` any partition, do not modify the partition table, do not touch Android's `userdata` / `super` / firmware partitions, and never touch any reserved `windows` partition.
> - This project does not distribute Apple system files or Qualcomm/Xiaomi firmware. Obtain the IPSW and firmware from official sources yourself.

> Developers & AI agents building from scratch? Start with the [Build Guide](../BUILD-GUIDE.md).
> Running into issues? Check the [Troubleshooting Guide](troubleshooting.md).

## Contents

1. [Before You Start & Safety Rules](#1-before-you-start--safety-rules)
2. [Step 1: Prepare Inputs](#2-step-1-prepare-inputs)
3. [Step 2: Generate Per-Device Identity](#3-step-2-generate-per-device-identity)
4. [Step 3: Auto-Adapt by RAM & Build](#4-step-3-auto-adapt-by-ram--build)
5. [Step 4: Path A — Zero-Write Volatile RAM Boot](#5-step-4-path-a--zero-write-volatile-ram-boot)
6. [Step 5: Path B/C — Persistence & Multi-OS Switching](#6-step-5-path-bc--persistence--multi-os-switching)
7. [Current Readiness](#7-current-readiness)

---

## 1. Before You Start & Safety Rules

| Item | Requirement |
| --- | --- |
| Hardware | Xiaomi Pad 8 Pro (Snapdragon 8 Elite SM8750, Adreno 830) |
| RAM | 12 / 16 / 24 GB. **Verified on hardware: 24 GB + OS4.0.5**; 12 / 16 GB window parameters are ready and pending live hardware verification |
| Storage | 256 / 512 GB / 1 TB UFS. Volatile RAM mode is storage-independent; persistence dynamically reads the device GPT via `tooling/linux/gpt-layout.py` |
| Stock ROM | OS3.0.303.0 or OS4.0.5 |
| Build host | **Pure glibc Linux** (tablet dual-boot Debian/Ubuntu or any Debian/Ubuntu x86_64/aarch64 — **zero Mac, zero Xcode**). See [`build-and-install.md`](build-and-install.md) for the complete from-scratch walkthrough |
| Display | 120 Hz only |

Hard rules:

- Always start with Path A (zero writes) on your first try. Persistence is an advanced option — see Step 5.
- Never `fastboot flash` `boot_a` / `boot_b`, `vendor_boot`, `init_boot`, or any firmware partition.
- Never write to `userdata`, `super`, `metadata`, or any reserved `windows` partition — detection scripts may only read their labels and boundaries.
- Never rebuild the system disk (seed) on a device that already has a persistent macOS installation; volatile RAM mode uses the bundled seed.

## 2. Step 1: Prepare Inputs

This project does not distribute Apple, Qualcomm, or Xiaomi files. Obtain each input from official sources and verify against the SHA-256 digests in `build.lock.json`:

| Input | Source |
| --- | --- |
| This repository (including submodule `Snapdragon8Elite-Hackintosh`) | GitHub |
| macOS 27.3 (`26C5035r`) UniversalMac IPSW | Official Apple download |
| Qualcomm firmware (GPU / Wi-Fi / Bluetooth) | Extracted from your own tablet's stock partitions (`vendor` / `odm`) or official OTA |
| Device firmware (`boot_a`, etc.) | Local device backup (`fastboot getvar` / backup tools) |

> [!NOTE]
> The 100% pure-Linux, zero-Mac end-to-end build scripts are now complete: see [`docs/en/build-and-install.md`](build-and-install.md) (includes the full Debian/Ubuntu `apt` dependency list, `apfs-dkms` + `apfsprogs`, `extract-macos-sdk.py`, pure-Linux IPSW decryption, and `make-systemos-linux.sh` / `make-k273-data-seed-linux.sh` / `gpt-layout.py`). If you already have a verified release bundle, jump straight to Step 4.

## 3. Step 2: Generate Per-Device Identity

Every device must generate its own unique identity — never copy someone else's (see [`tools/gen-identity.py`](../../tools/gen-identity.py) · [direct download](https://github.com/mccding/Snapdragon8Elite-Hackintosh/raw/main/tools/gen-identity.py)):

```bash
python3 tools/gen-identity.py
```

Adapted from `gen-identity.py` in `sqlsec/Snapdragon-Hackintosh` (MIT License, see `NOTICE`). It generates five fields and writes them to the gitignored `config/machine.env` (mode `0600`), which `tooling/adt/make-piano-adt.py` reads and injects automatically at build time:

| Field | Injection target |
| --- | --- |
| `PIANO_SERIAL` (10-char Apple randomized serial) | ADT root `serial-number` |
| `PIANO_MLB` (17-char Crockford main logic board serial) | ADT root `mlb-serial-number` + NVV3 bank |
| `PIANO_ROM` (6-byte locally administered unicast Wi-Fi MAC) | `/chosen/mac-address-wifi0` + NVV3 bank |
| `PIANO_MAC_PREFIX` (4-byte MAC prefix) | Consistency check baseline for `PIANO_ROM` |
| `PIANO_PLATFORM_UUID` (UUIDv4) | Generated uniquely per device |

`make-piano-adt.py` also injects a 64 KiB `NVV3` `/chosen/nvram-proxy-data` (CRC32-verified, carrying `{MLB, ROM}` under XNU's `4D1EDE05-…` GUID, paired with `/chosen/nvram-raw = 0`) — this is the MLB/ROM injection point required by iCloud / Apple ID (earlier documentation notes claiming "no injection point" are obsolete; `--unique-chip-id` is still supplied per device and is not generated by `gen-identity.py`). If identity fields are incomplete, the build prints a prominent stderr warning (or fails outright with `--require-identity`).

## 4. Step 3: Auto-Adapt by RAM & Build

### Single-Package Layout

```text
Snapdragon8Elite-Hackintosh-package/
├── boot-piano-macos-ram-24g.img      # 24 GB variant (21 GiB window)
├── boot-piano-macos-ram-16g.img      # 16 GB variant (13 GiB window)
├── boot-piano-macos-ram-12g.img      # 12 GB variant (8 GiB window)
├── boot-piano-uefi-ram.img           # UEFI-only image (menu / debugging)
├── install-volatile.py               # Unified entry: detect RAM → pick variant → verify
├── manifest.json                     # Per-variant SHA-256, RAM tier & window
├── ISSUE_TEMPLATE.md                 # Feedback template
└── LICENSES/                         # Component licenses
```

Total size is ~655 MiB (three macOS images at ~214 MiB each + UEFI image at ~11 MiB). Prebuilt variants + an auto-selection script are used instead of repacking images on the user's PC: FD, DTB, KC, trustcache, and seed are RAM-independent, built once and shared; variants differ only in two ADT parameters (`--ram-window` and `data-volatile-mib`). Prebuilt variants are verified on the build host with zero rewriting on the user's PC, preventing repacking-induced boot failures.

Open-source boundary: the public repository never distributes `.img`, KC, seed, or Apple/Qualcomm binaries. Users build the exact same package layout locally using their own IPSW and device firmware; anyone with a verified package uses the same `install-volatile.py` entry point.

### RAM Window Mapping

| RAM | XNU Window | Volatile Data Disk | Status |
| --- | --- | --- | --- |
| 24 GB | 21 GiB (`0x540000000`) | 3 GiB | **Verified** (`fix14-21g`) |
| 16 GB | 13 GiB (`0x340000000`) | 3 GiB | Pending verification |
| 12 GB | 8 GiB (`0x200000000`) | 2 GiB | Pending verification |

### Why Only Two Parameters Vary with RAM

FD, DTB, Kernel Collection (KC), trustcache, and seed are RAM-independent — built once and shared across all three RAM tiers. Only two parameters change with RAM:

- ADT's `--ram-window` (memory window);
- `data-volatile-mib` (volatile Data disk size).

### Automatic RAM Detection Rules

Primary method: `adb shell cat /proc/meminfo`, parsing `MemTotal` (in kB):

| `MemTotal` | Variant | XNU Window | Volatile Data Disk | Status |
| --- | --- | --- | --- | --- |
| ≥ 18 GiB (~18,874,368 kB; 24 GB device reads ~22,966,628 kB) | `24g` | 21 GiB (`0x540000000`) | 3 GiB | ✅ Verified (24 GB / OS4.0.5) |
| ≥ 13 GiB and < 18 GiB | `16g` | 13 GiB (`0x340000000`) | 3 GiB | ⏳ Pending hardware verification |
| < 13 GiB | `12g` | 8 GiB (`0x200000000`) | 2 GiB | ⏳ Pending hardware verification |

12 GB is sufficient: the compressed seed only keeps ~82.9 MB of non-zero pages resident in memory, leaving headroom alongside the 8 GiB window and 2 GiB volatile Data disk.

**Do NOT use `fastboot getvar` for RAM detection**: Xiaomi / Qualcomm ABL does not guarantee a standardized DDR/RAM size variable across bootloader versions.

When `adb` is unavailable (e.g., the tablet is already in fastboot or USB debugging is disabled), the script safely falls back to the `12g` variant (an 8 GiB window fits safely on 12 / 16 / 24 GB hardware), or you can explicitly override with `--ram 24|16|12` after confirming your device's RAM.

### What `install-volatile.py` Does

```bash
python3 install-volatile.py
```

1. Automatically detects RAM per the table above and selects the matching variant;
2. Verifies the variant's SHA-256 against `manifest.json`;
3. Prints the exact `fastboot boot` command.

### Automatic Storage Capacity Detection Rules

- **Path A (`data-persist=0`)**: Independent of UFS capacity (identical across 256 GB / 512 GB / 1 TB), with zero reads or writes to any UFS partition.
- **Path B/C (persistence)**: Read-only detection via `adb shell` (`cat /sys/block/sda/size`, `sgdisk -p /dev/block/sda`) or `fastboot getvar partition-size:macos` when supported. Locates the partition by GPT label (`native-ufs-root-part=macos`) rather than hardcoding a partition number or fixed end LBA (`257780730` was specific to one 1 TB test device); dynamically computes `data-store-lba = store_first(macos_end_lba, store_blocks)` and validates with `check_store_size` before allowing any write. The detector must identify and exclude all Android partitions (`userdata`, `super`, `metadata`, `boot_b`, all firmware partitions) and any reserved `windows` partition, exiting non-zero immediately if the planned LBA overlaps them or the layout cannot be recognized.

### Build Gates & Firmware Pins

Before packing, every variant must pass the 5 binary KC/image hard gates in `tools/check-kc-gates.py` (keep-set closure, NativeUfs symbol ABI, store guard, trustcache pairing, memory window cap), run automatically before linking by `build.sh`; `gen/` is cleaned before building to prevent stale firmware pins from another ROM.

GPU firmware pins are auto-generated by `tooling/metal/stage-piano-gpu-firmware.py --auto-pins` from your own extracted firmware blobs, producing matching `Pins.h` + `Firmware.c` for both OS3.0.303 and OS4.0.5. Never commit extracted proprietary firmware blobs to the repository.

### Builder Steps (100% Pure-Linux, Zero-Mac End-to-End Pipeline)

See [`docs/en/build-and-install.md`](build-and-install.md) for the complete commands and dependency list (or run `bash tooling/linux/build-all-linux.sh --dry-run`):

1. Run `sudo bash tooling/linux/install-host-deps.sh` to install all Debian/Ubuntu dependencies, `apfs-dkms`/`apfsprogs`, `ipsw`, `/opt/unixnu-linux` (`ld64-956.6`), and Rust `nightly`;
2. Extract `MacOSX.sdk` purely on Linux using `7z x` + `tooling/linux/extract-macos-sdk.py` (or `--fetch-apple-cdn`);
3. Run `tooling/repro/fetch-ipsw.py` (Linux `ipsw fw aea` + `lzfse`), `tooling/k273/make-systemos-linux.sh` (10240 MiB), `tooling/userland/make-k273-data-seed-linux.sh`, and `tooling/k273/make-root-image.sh`;
4. Run `python3 tools/gen-identity.py` to generate your per-device 3-codes;
5. Build the kernel, FD, kexts, Metal V2, KC, and 120 Hz RAM image, passing all 6/6 hard gates in `tools/check-kc-gates.py`;
6. Validate partitions with `tooling/linux/gpt-layout.py`, safely write `/dev/disk/by-partlabel/macos`, then `fastboot boot` from your host PC.

## 5. Step 4: Path A — Zero-Write Volatile RAM Boot

Recommended first step for everyone: `data-persist=0`, zero UFS writes, independent of UFS capacity.

1. **Prerequisites**: OS3.0.303.0 or OS4.0.5, unlocked bootloader, and a host PC with `adb`, `fastboot`, and Python 3.
2. **Connect the tablet and run the entry script**:

   ```bash
   python3 install-volatile.py
   ```

   Automatically detects RAM → selects the variant → verifies SHA-256 against `manifest.json` → prints the command.
3. **Enter Fastboot and boot**:

   ```bash
   fastboot boot boot-piano-macos-ram-<variant>.img
   ```

   where `<variant>` is `24g`, `16g`, or `12g`.
4. **First-boot check**: After the UniXNU menu appears, macOS boots to the desktop (Finder / Dock / Terminal usable); first boot takes a few minutes. The OS runs entirely in RAM and disappears on power-off, leaving the device untouched.
5. **Return to Android**: Simply power off and turn the tablet back on normally (nothing was flashed).
6. **Submit feedback**: Use `ISSUE_TEMPLATE.md` in the package to open a GitHub Issue, including your stock ROM version, RAM size, image variant SHA-256, and console log.

## 6. Step 5: Path B/C — Persistence & Multi-OS Switching

> [!WARNING]
> This is an advanced workflow and full automation scripts are not yet released. Do not partition manually unless you know what you are doing, and never touch Android partitions or any `windows` partition.

Persistent Data requires a GPT partition labeled `macos`. `data-store-lba` must be computed from that partition's **actual end LBA** (`store_first(end, store_blocks)`) — never hardcode `257780730`, which was specific to one 1 TB test device. The computed value must pass `check_store_size` and the read-only `detect-layout.py` check.

The boot architecture uses the UniXNU menu: BootShim + UniXNU FD in `boot_a` → `unixnu.toml` on ESP → macOS / Android (HyperOS) / Debian; any optional `windows` partition is strictly excluded from modification.

Automated partitioning/install scripts (`detect-layout.py` / `plan.py` / `apply.sh`) are not yet released; no partition is written until they are.

### 6.1 One-Click Hot Upgrade for Existing Installs (No System Volume Reflash)

Existing users can upgrade to the new runtime without reflashing the system volume in three steps:

1. Clear legacy manual immutable flags:

   ```bash
   sudo chflags -R nouchg,noschg /private/var/piano /usr/local/libexec/piano-*
   ```

2. On first setup or after a major macOS update, stage Dynamic Island using your native `MenuBarAgent` (zero system-volume writes via `bindfs`, does not touch TrustCache):

   ```bash
   sudo ./tooling/native/piano-bluetooth/install-dynamic-island.sh --binary <path-to-native-MenuBarAgent> --mode bindfs
   ```

   Rollback: `sudo umount /System/Library/CoreServices/MenuBarAgent.app/Contents/MacOS`

3. One-click sync:

   ```bash
   sudo ./tooling/userland/sync-runtime.sh --apply --gpu-bundle <gpu-dir> --bt-runtime-dir <bt-runtime-dir> --dynamic-island <bt-runtime-dir>
   ```

## 7. Current Readiness

| Item | Status |
| --- | --- |
| 24 GB / 1 TB / OS4.0.5 persistent RAM boot (`data-persist=2`, `fix14-21g`) | ✅ Verified |
| 24 GB volatile RAM mode (`data-persist=0`) | ✅ Verified (2026-11-12) |
| 12 / 16 GB window variants | ⏳ Pending hardware verification |
| 256 / 512 GB storage capacities | ⏳ Pending verification |
| `install-volatile.py` | ✅ Implemented (offline unit tests pass; pending 12/16 GB live verification) |
| `gen-identity.py` | ✅ Implemented ([direct download](https://github.com/mccding/Snapdragon8Elite-Hackintosh/raw/main/tools/gen-identity.py), offline unit tests pass) |
| Pure-Linux zero-Mac IPSW → SystemOS → Seed → `root.img` → image pipeline | ✅ Implemented (`install-host-deps.sh`, `extract-macos-sdk.py`, `make-systemos-linux.sh`, `make-k273-data-seed-linux.sh`, `gpt-layout.py`, `build-all-linux.sh`) |
| Persistence (Path B/C) | ✅ `gpt-layout.py` read-only planning & protection checks ready; follow [`build-and-install.md`](build-and-install.md) §7 |

Check the [Troubleshooting Guide](troubleshooting.md) first if you run into issues, then open an Issue.
