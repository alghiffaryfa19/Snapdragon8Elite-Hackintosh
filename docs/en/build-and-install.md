# Xiaomi Pad 8 Pro (`piano` / SM8750) From-Scratch Triple-Boot Guide: Keep Android + Install Ubuntu 26.04 + 100% Pure-Linux Build & Boot of macOS 27.3

> **Target device**: Xiaomi Pad 8 Pro (codename `piano`, Snapdragon 8 Elite / SM8750; supports 8 GB / 12 GB / 16 GB / 24 GB RAM and 256 GB / 512 GB / 1 TB UFS storage)  
> **Target setup**: **Rootless** stock Android retention + Slot A cold-boot Ubuntu 26.04 mainline Linux + **100% pure-Linux (zero Mac build host, zero Xcode, zero Apple ID)** from-scratch compilation, signing, packaging, and booting of **120 Hz native hardware-accelerated (Native Metal V2) macOS 27.3 (`26C5035r`) with a large persistent Data volume** directly inside Ubuntu on the tablet  
> **Target audience**: Regular users (copy-and-paste commands) and AI Agents (every chapter includes preconditions, destructive-operation confirmation gates, and verification assertions)

---

## Table of Contents

- [Chapter 0: Architecture Overview, Safety Red Lines & Prerequisites](#chapter-0-architecture-overview-safety-red-lines--prerequisites)
- [Chapter 1: Rootless RAM-Only Backup, Device Calibration Extraction & HyperOS 4 Adaptation](#chapter-1-rootless-ram-only-backup-device-calibration-extraction--hyperos-4-adaptation)
- [Chapter 2: Triple-Boot GPT Partitioning & Installing Ubuntu 26.04 (Slot A Cold Boot)](#chapter-2-triple-boot-gpt-partitioning--installing-ubuntu-2604-slot-a-cold-boot)
- [Chapter 3: Pure-Linux Build Environment Setup on Tablet Ubuntu (Optional CN Mirrors)](#chapter-3-pure-linux-build-environment-setup-on-tablet-ubuntu-optional-cn-mirrors)
- [Chapter 4: 100% Pure-Linux Build & Flash of the macOS 27.3 System Volume (`root.img`)](#chapter-4-100-pure-linux-build--flash-of-the-macos-273-system-volume-rootimg)
- [Chapter 5: 100% Pure-Linux Build of Kernel, UEFI FD, Native Drivers & Native Metal V2](#chapter-5-100-pure-linux-build-of-kernel-uefi-fd-native-drivers--native-metal-v2)
- [Chapter 6: 3-Code ADT, Large Persistent Data Volume, 6/6 Hard Gates & RAM Image Packing](#chapter-6-3-code-adt-large-persistent-data-volume-66-hard-gates--ram-image-packing)
- [Chapter 7: Pull Image to Host, `fastboot boot` to Desktop & Triple-Boot Switching / Rollback](#chapter-7-pull-image-to-host-fastboot-boot-to-desktop--triple-boot-switching--rollback)
- [Chapter 8: Pure UniXNU ESP Multi-OS Menu (`tooling/linux/deploy-esp-multiboot.py`, Auto-Detect 3/4-OS)](#chapter-8-pure-unixnu-esp-multi-os-menu-toolinglinuxdeploy-esp-multibootpy-auto-detect-34-os)
- [Appendix: AI Agent Checkpoints & Privacy Rules](#appendix-ai-agent-checkpoints--privacy-rules)

---

## Chapter 0: Architecture Overview, Safety Red Lines & Prerequisites

### 0.1 Core Approach & Role Split

The entire workflow requires no Android root (no Magisk / KernelSU), no separate Mac build machine, and no Apple ID login:

| Device | Responsibilities |
|---|---|
| **Host PC** (Windows / macOS / Linux) | Used only for: (1) running `fastboot` / `telnet` / `ssh` / `scp`; (2) storing the full stock UFS backup; (3) pulling the built macOS RAM boot image from the tablet and running `fastboot boot` |
| **Xiaomi Pad 8 Pro (Ubuntu 26.04 mode)** | Handles **100% of compilation, cross-linking, 4K AMFI signing, TrustCache generation, APFS image assembly, KC linking, ADT injection, and writing the `macos` partition** |

### 0.2 Four Non-Negotiable Safety Red Lines

| ID | Red Line | Reason |
|---|---|---|
| **R1** | **NEVER run `fastboot flash boot_a` / `boot_b` with a macOS image** | macOS is always RAM-booted via **`fastboot boot <ram-image.img>`**; flashing a boot slot risks making the device unbootable |
| **R2** | **Back up all 6 UFS LUNs + critical stock partitions BEFORE modifying the GPT** | Guarantees 100% lossless restoration to stock Android at any time |
| **R3** | **If the tablet has a reserved OS partition (such as `windows`), NEVER touch or overwrite its boundaries** | Any partitioning plan only carves space from the tail of `userdata` |
| **R4** | **Once the persistent Data volume (`PIANO_DATA_PERSIST=2`) is enabled and the base seed is pinned, NEVER overwrite `scratch-data.img` or change `data-store-lba`** | Prevents wiping your macOS personal Data volume |

### 0.3 Prerequisites & Reference Repositories

1. **Tablet prerequisites**:
   - Xiaomi Pad 8 Pro with unlocked bootloader (**root is NOT required**);
   - Charged battery (recommended `>= 70%`) and a reliable USB data cable.
2. **Host PC software**:
   - `fastboot`, `adb` (Android Platform Tools)
   - `git`, `python3`, `curl`, `ssh`, `scp`, `telnet` (or `nc`)
   - If editing GPT partitions on host: `sgdisk` (`gdisk`), or perform it directly inside maintenance mode / Ubuntu
3. **Clone both upstream open-source repositories into your host PC working directory `<WORK_DIR>`** (e.g., `~/piano-work`):

```bash
export WORK_DIR=~/piano-work
mkdir -p "$WORK_DIR" && cd "$WORK_DIR"

git clone https://github.com/yzddmr6/xiaomipad-8pro-mainline.git
git clone https://github.com/mccding/Snapdragon8Elite-Hackintosh.git
```

### 0.4 Storage Capacity Planning Reference (256 GB / 512 GB / 1 TB)

> **Hard constraints**:
> - The prebuilt `root.sparse.img` from `xiaomipad-8pro-mainline` is a fixed **60 GiB**, so **`linux_rootfs` must be `>= 60 GiB`**;
> - To run the full macOS 27.3 build, IPSW decryption, and image assembly 100% locally inside tablet Ubuntu, **`linux_data` (mounted at `/home`) should be `>= 80 GiB`** (peak usage is ~65–75 GiB; flashing `root.img` to the `macos` partition and cleaning intermediate images frees ~34 GiB).

| Device Storage | `userdata` (Android) | `linux_rootfs` (`/`) | `linux_data` (`/home`) | `macos` partition (`root.img` + persistent Data volume) |
|---|---|---|---|---|
| **1 TB** (recommended example) | `80 GiB` | `60 GiB` | `80 GiB` | All remaining space (~`717.5 GiB` → `25.2 GiB` System + **`680 GiB`** persistent Data + `1 GiB` reserve) |
| **512 GB** | `64 GiB` | `60 GiB` | `80 GiB` | All remaining space (~`265 GiB` → `25.2 GiB` System + **`230 GiB`** persistent Data + `1 GiB` reserve) |
| **256 GB** | `48 GiB` | `60 GiB` | `72 GiB` | All remaining space (~`50 GiB` → `25.2 GiB` System + **`20 GiB`** persistent Data + `1 GiB` reserve) |

### 0.5 RAM Tier Adaptation Matrix (8 GB / 12 GB / 16 GB / 24 GB)

Across all RAM configurations, **UEFI FD, XNU kernel, all 27 native drivers, Native Metal V2, and `root.img` are 100% identical and do not need to be recompiled per RAM tier**. The only thing that differs per RAM size is the **contiguous XNU main memory window in the ADT (`/chosen:darwinboot-memory-size` / `PIANO_RAM_WINDOW`)**, plus swap configuration during local compilation on 8 GB / 12 GB models.

**Hardware background**: The lower ~**3 GiB** of SM8750 physical RAM (around `0x80000000` + `0x880000000..0x8c0000000`) holds Qualcomm firmware, Gunyah Hypervisor, and boot framebuffer carveouts and cannot be handed to XNU as a single contiguous main memory region. Contiguous hole-free RAM begins at **`0x8c0000000` and above** (so XNU's usable main memory is roughly `Total RAM - 3 GiB`, minus a 2 MiB alignment margin). The remaining fragmented low-RAM holes are reclaimed into a dedicated GPU Tier pool via `--extra-ram`.

| RAM Tier | Contiguous RAM above `0x8c0000000` | Recommended `PIANO_RAM_WINDOW` | Key `~/.config/piano/env` vars | Local Build Swap Advice | Verified Support Status |
|---|---|---|---|---|---|
| **24 GB** | **21 GiB** (`0x8c0000000..0xe00000000`) | `0x53fe00000` (21 GiB - 2 MiB) | `PIANO_RAM_GB=24`<br>`PIANO_EXTRA_RAM=1` | No extra swap needed (`JOBS=$(nproc)`) | Fully hardware-verified (incl. ~802 MiB GPU pool) |
| **16 GB** | **13 GiB** (`0x8c0000000..0xc00000000`) | `0x33fe00000` (13 GiB - 2 MiB, repo default) | `PIANO_RAM_GB=16`<br>`PIANO_EXTRA_RAM=1` | No extra swap needed (`JOBS=$(nproc)`) | Fully hardware-verified, out of the box |
| **12 GB** | **9 GiB** (`0x8c0000000..0xb00000000`) | `0x23fe00000` (9 GiB - 2 MiB) or conservative `0x200000000` (8 GiB) | `PIANO_RAM_GB=12`<br>`PIANO_EXTRA_RAM=1` | Recommend **8 GiB** swapfile (`JOBS=6`) | Supported out of the box (DarwinBoot auto-shrinks > 8 GiB down to 8 GiB floor) |
| **8 GB** | **~4–5 GiB** (below 8 GiB) | **Cannot use default/12G/16G profiles**; set `0x100000000` (4 GiB) or `0x13fe00000` (5 GiB - 2 MiB) based on live `/proc/iomem` | `PIANO_RAM_WINDOW=0x100000000` (or measured `0x13fe00000`)<br>`PIANO_EXTRA_RAM=1` | **Required**: **12–16 GiB** swapfile (`JOBS=4`) to avoid LLVM/XNU OOM | Experimental tier (see Section 6.3 for 8 GB steps) |

> **Why can't an 8 GB device boot a 12G/16G/24G image directly?**  
> DarwinBoot's automatic shrink floor (`DARWIN_WINDOW_FLOOR`) is fixed at **`8 GiB` (`0x200000000`)**: whenever the ADT requests more than 8 GiB and the device has less than 8 GiB of contiguous RAM, DarwinBoot refuses to boot. Conversely, if the ADT **directly requests `<= the device's actual contiguous block`** (any 2 MiB-aligned value between `256 MiB` and `21 GiB`, such as `0x100000000` = 4 GiB), the exact same UEFI FD allocates that value without any firmware changes.

---

## Chapter 1: Rootless RAM-Only Backup, Device Calibration Extraction & HyperOS 4 Adaptation

### 1.1 Download `xiaomipad-8pro-mainline` Release Assets

Download the latest release from `https://github.com/yzddmr6/xiaomipad-8pro-mainline/releases` (this guide uses `v1.6.7` as an example) into `$WORK_DIR/release/`, including at least:

- `boot-ram-maintenance.img` (rootless RAM-only maintenance environment)
- `boot-ram-check.img` (RAM-only Ubuntu test boot image; does not touch boot slots)
- `root.sparse.img.zst` (Ubuntu 26.04 rootfs sparse image)
- `boot.img`, `vendor_boot.img`, `init_boot.img`, `dtbo.img` (Ubuntu 4-part boot set)
- `SHA256SUMS` (checksums)

Verify integrity and decompress `root.sparse.img.zst` after downloading:

```bash
cd "$WORK_DIR/release"
sha256sum -c SHA256SUMS   # On macOS host, use: shasum -a 256 -c SHA256SUMS
zstd -d root.sparse.img.zst -o root.sparse.img
```

### 1.2 Boot the Rootless Maintenance Image and Establish USB Networking

1. Power off the tablet, hold **Volume Down + Power** to enter **Fastboot** mode, and connect USB to your host PC.
2. Confirm the device is detected and **RAM-boot** the maintenance image (zero partition writes):

```bash
fastboot devices
fastboot boot "$WORK_DIR/release/boot-ram-maintenance.img"
```

3. After ~10–15 seconds, a USB network interface (RNDIS / CDC Ethernet) will appear on the host PC. Assign a static IP on the host interface if not auto-assigned (maintenance image default subnet: host gateway `.1`, tablet maintenance IP `.2`; see `xiaomipad-8pro-mainline` `docs/INSTALL.md` for the exact subnet), then test connectivity (`<MAINT_IP>` below is the tablet's maintenance IP):

```bash
ping -c 2 <MAINT_IP>
telnet <MAINT_IP> 2323
```

> **Tip**: The writable RAM disk inside the maintenance image is **`/run/`** (`tmpfs`). Put temporary archives in `/run/` rather than `/tmp/`.

### 1.3 Full Read-Only Backup of All 6 UFS LUN GPTs & Stock Partitions

In the maintenance shell (`telnet <MAINT_IP> 2323`), run read-only backups and pull them to `$WORK_DIR/backup/` on your host PC (**NEVER commit personal backup directories to any Git repository**):

1. Inspect partition tables and the current active slot in maintenance mode:

```sh
mkdir -p /run/backup
for d in sda sdb sdc sdd sde sdf; do
  dd if=/dev/$d of=/run/backup/gpt-${d}-primary.bin bs=4096 count=34
  sgdisk -p /dev/$d > /run/backup/sgdisk-${d}.txt
done
cat /proc/cmdline > /run/backup/cmdline.txt
```

2. Follow the read-only backup steps in `xiaomipad-8pro-mainline/docs/INSTALL.md` and `docs/RESTORE-STOCK.md` to dump the active slot's stock `boot`, `init_boot`, `vendor_boot`, `dtbo`, `vbmeta`, `vbmeta_system`, plus `persist`, `modemst1/2`, `fsg`, `nvdata`, and other critical partitions. Transfer everything to `$WORK_DIR/backup/` on your host PC and verify non-zero sizes and SHA-256 digests.

### 1.4 Extract the 7 Per-Device Private Hardware Calibration & Wireless Files

Still in maintenance mode, follow `xiaomipad-8pro-mainline/docs/INSTALL.md` to extract your tablet's device-specific files and save them to `$WORK_DIR/device-private/` on your host PC:

| Filename | Purpose |
|---|---|
| `thp-calibration.json` | Factory touchscreen IC (Goodix / BOE, etc.) calibration parameters |
| `wlan-address` | Device's fixed Wi-Fi MAC address |
| `bluetooth-address` | Device's fixed Bluetooth MAC address (**required later for macOS Bluetooth / AirDrop**) |
| `sensor-registry.tar` | Device's sensor registry |
| `boot-profile.json` | Stock AVB boot header parameters and rollback index |
| `boot-signing.pem` | Local AVB re-signing key |
| `boot-partitions.json` | Local boot partition layout metadata |

### 1.5 Critical BOE Panel Check: Must Set `"invert_y": true`

In maintenance mode (or right after first booting Ubuntu), check your tablet's display panel vendor:

```sh
dmesg | grep -iE 'panel|boe|csot|thp'
cat /run/private/thp-calibration.json
```

> **BOE Panel Rule**: If your tablet has a **BOE panel** (e.g., `project_vendor_id` is `26` in `thp-calibration.json`, or `dmesg` explicitly reports a `BOE` panel), you **MUST add `"invert_y": true` at the top level of `thp-calibration.json`**, otherwise touch Y-axis input will be inverted in Ubuntu!

```json
{
  "invert_y": true,
  "project_vendor_id": 26
}
```

### 1.6 HyperOS 4 Rollback Index Adaptation (Only Needed on Newer Stock ROMs)

If your stock Android (e.g., HyperOS 4) has a higher AVB `rollback_index` in `boot-profile.json` than the prebuilt release package (e.g., `1785542400` vs. `1769904000`), **you do NOT need to downgrade Android** — simply use the tools in `xiaomipad-8pro-mainline` with your extracted `boot-profile.json` + `boot-signing.pem` to repack and re-sign the release Ubuntu boot images, then verify with `avbtool.py verify_image`.

**✅ Chapter 1 Acceptance Assertions**:
- Host `$WORK_DIR/backup/` contains all 6 LUN GPT backups + stock boot partition backups;
- Host `$WORK_DIR/device-private/` contains all 7 files listed above, and BOE panels have `"invert_y": true` confirmed.

---

## Chapter 2: Triple-Boot GPT Partitioning & Installing Ubuntu 26.04 (Slot A Cold Boot)

### 2.1 Offline Generation & Verification of the Triple-Boot GPT

> **⚠️ AI Agent Checkpoint 1**: Before ANY disk write, display a side-by-side table of old vs. new partition start/end LBAs and sizes, confirm that **no stock partition other than the tail of `userdata` is modified**, and wait for explicit user confirmation before writing.

Using a **1 TB model (Android 80 GiB + `linux_rootfs` 60 GiB + `linux_data` 80 GiB + `macos` remaining ~717.5 GiB)** as an example (all logical sectors are `4096` bytes, 1 MiB aligned):

1. On the host PC or in maintenance mode, start from `gpt-sda-primary.bin`, shrink only `userdata` to the target size (e.g., `80 GiB`), and create three GPT partitions in order in the unallocated space behind it:
   - `linux_rootfs`: `60 GiB` (Linux filesystem GUID `0FC63DAF-8483-4772-8E79-3D69D8477DE4`)
   - `linux_data`: `80 GiB` (Linux filesystem GUID `0FC63DAF-8483-4772-8E79-3D69D8477DE4`)
   - `macos`: all remaining space (Apple APFS GUID `7C3457EF-0000-11AA-AA11-00306543ECAC` or Basic Data partition, with partition label strictly `macos`)
2. Run `sgdisk --verify` to confirm zero overlaps and valid CRC32 checksums, and verify that stock partitions `1..N-1` have 100% identical start/end LBAs.
3. In maintenance mode, **write the backup GPT first, then the primary GPT**, and verify by reading back with `partprobe /dev/sda` and `sgdisk -v /dev/sda`.

> **Note on keeping stock Android**: After shrinking `userdata`, if stock Android prompts to reformat the resized `userdata` the first time you switch back to Android, follow stock Recovery's prompt to format Data (this only affects Android data and does not touch `linux_*` or `macos` partitions).

### 2.2 Write the Ubuntu 26.04 Rootfs and Stage Device Calibration

> **⚠️ AI Agent Checkpoint 2**: Confirm the exact partition numbers for `linux_rootfs`, `linux_data`, and `macos` with the user before writing.

1. Reboot the tablet into Fastboot (or write directly in maintenance mode) and flash `root.sparse.img` to `linux_rootfs`:

```bash
# Option A: Flash linux_rootfs directly from host PC in Fastboot
fastboot flash linux_rootfs "$WORK_DIR/release/root.sparse.img"
```

2. RAM-boot `boot-ram-maintenance.img` again, initialize `linux_data`, and inject your 7 calibration files:

```sh
# Format linux_data (FIRST TIME ONLY!)
mkfs.ext4 -L linux_data /dev/disk/by-partlabel/linux_data

# Mount linux_rootfs and copy device calibration
mkdir -p /run/mnt/root
mount /dev/disk/by-partlabel/linux_rootfs /run/mnt/root
mkdir -p /run/mnt/root/etc/piano

# Place the 7 files extracted in Chapter 1 (including invert_y: true for BOE) into /run/mnt/root/etc/piano/
cp /run/private/thp-calibration.json /run/mnt/root/etc/piano/
cp /run/private/wlan-address         /run/mnt/root/etc/piano/
cp /run/private/bluetooth-address    /run/mnt/root/etc/piano/
cp /run/private/sensor-registry.tar  /run/mnt/root/etc/piano/
cp /run/private/boot-profile.json    /run/mnt/root/etc/piano/
cp /run/private/boot-signing.pem     /run/mnt/root/etc/piano/
cp /run/private/boot-partitions.json /run/mnt/root/etc/piano/

# Mount linux_data at /home in /etc/fstab (by actual UUID or PARTLABEL)
grep -q 'PARTLABEL=linux_data' /run/mnt/root/etc/fstab || \
  echo 'PARTLABEL=linux_data /home ext4 defaults,noatime 0 2' >> /run/mnt/root/etc/fstab

sync && umount /run/mnt/root
```

### 2.3 RAM-Test Ubuntu and Commit to Slot A Cold Boot

1. Reboot into Fastboot and test-boot via the RAM check image first (does not modify Slot A yet):

```bash
fastboot boot "$WORK_DIR/release/boot-ram-check.img"
```

2. Once Ubuntu 26.04 reaches the desktop, complete initial user setup (`<LINUX_USER>` below) and verify:
   - Touch orientation is correct (not inverted on BOE panels);
   - Wi-Fi / Bluetooth MACs match your `wlan-address` / `bluetooth-address`;
   - Connect to Wi-Fi, open a terminal, enable SSH, and record the tablet's LAN IP (`<TABLET_IP>`):

```bash
sudo apt-get update && sudo apt-get install -y openssh-server
sudo systemctl enable --now ssh
ip -4 addr show wlan0
```

3. **Commit Ubuntu to Slot A (preserving one-command switch back to Android)**:

> **⚠️ AI Agent Checkpoint 3**: Explicit user confirmation is required before writing Slot A.

```bash
# Import stock Android boot backup for future switching
sudo piano-boot-switch import-android

# Generate and sign boot set for the running Ubuntu kernel (does not touch Slot A yet)
sudo piano-boot-update "$(uname -r)"

# Switch Slot A to Ubuntu and cold-reboot to verify
sudo piano-boot-switch to-ubuntu --reboot
```

**✅ Chapter 2 Acceptance Assertions**:
- With USB unplugged, the tablet cold-boots directly into Ubuntu 26.04 desktop (~14 seconds);
- `df -h / /home` shows `/` ~`60G` and `/home` ~`80G`;
- `lsblk -o NAME,PARTLABEL,SIZE /dev/sda` shows the `macos` partition with the expected size;
- Host PC can reliably SSH into the tablet via `ssh <LINUX_USER>@<TABLET_IP>`.

---

## Chapter 3: Pure-Linux Build Environment Setup on Tablet Ubuntu (Optional CN Mirrors)

> All commands in **Chapters 3 through 6** run inside the **tablet's Ubuntu 26.04 terminal (or over SSH to the tablet)**. Do **NOT** compile anything on the host PC.

### 3.1 (Optional) Configure Mainland China Mirrors

Ubuntu 26.04 ARM64 uses DEB822 apt sources. If you are in mainland China, switch APT, pip, Rust, and LLVM to Tsinghua / rsproxy mirrors:

```bash
# 1. Ubuntu 26.04 ARM64 (ubuntu-ports) APT mirror
sudo cp /etc/apt/sources.list.d/ubuntu.sources /etc/apt/sources.list.d/ubuntu.sources.bak
sudo sed -i 's|http://ports.ubuntu.com/ubuntu-ports|https://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports|g' \
  /etc/apt/sources.list.d/ubuntu.sources

# 2. pip mirror
mkdir -p ~/.config/pip
cat > ~/.config/pip/pip.conf <<'EOF'
[global]
index-url = https://pypi.tuna.tsinghua.edu.cn/simple
trusted-host = pypi.tuna.tsinghua.edu.cn
EOF

# 3. Rustup / Cargo mirror (rsproxy.cn)
cat >> ~/.bashrc <<'EOF'
export RUSTUP_DIST_SERVER="https://rsproxy.cn"
export RUSTUP_UPDATE_ROOT="https://rsproxy.cn/rustup"
EOF
source ~/.bashrc
mkdir -p ~/.cargo
cat > ~/.cargo/config.toml <<'EOF'
[source.crates-io]
replace-with = 'rsproxy-sparse'
[source.rsproxy-sparse]
registry = "sparse+https://rsproxy.cn/index/"
[net]
git-fetch-with-cli = true
EOF
```

### 3.2 Install Complete Linux Build Dependencies & `lld-24`

1. Clone the public repository on the tablet at `/home/<LINUX_USER>/work/Snapdragon8Elite-Hackintosh`:

```bash
mkdir -p ~/work && cd ~/work
git clone https://github.com/mccding/Snapdragon8Elite-Hackintosh.git
cd Snapdragon8Elite-Hackintosh
```

2. Install all base build packages (covers XNU cross-compilation, UEFI EDK2, APFS image creation, Metal V2, Python gates, and image packing):

```bash
sudo apt-get update
sudo apt-get install -y \
  build-essential clang lld llvm llvm-dev \
  gcc-aarch64-linux-gnu g++-aarch64-linux-gnu \
  nasm acpica-tools cmake ninja-build meson pkg-config \
  bison flex gperf libssl-dev libffi-dev libzstd-dev zlib1g-dev \
  liblzma-dev libxml2-dev libncurses-dev libfuse3-dev \
  dosfstools mtools parted gdisk 7zip zstd fuse3 \
  dkms apfsprogs pahole dwarves \
  git curl wget rsync unzip cpio xz-utils \
  python3 python3-pip python3-venv python3-dev \
  python3-pefile python3-yaml python3-requests python3-cryptography \
  python3-mako python3-packaging python3-toml \
  uuid-dev libelf-dev bc kmod
```

3. **Install `lld-24` (required for Native Metal V2 `arm64e` `-fixup_chains` + PAC linking)**:

```bash
# Add apt.llvm.org / TUNA llvm-apt repository and install lld-24
curl -fsSL https://apt.llvm.org/llvm-snapshot.gpg.key | \
  sudo gpg --dearmor -o /usr/share/keyrings/llvm-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/llvm-archive-keyring.gpg] https://apt.llvm.org/resolute/ llvm-toolchain-resolute-24 main" | \
  sudo tee /etc/apt/sources.list.d/llvm-24.list
# In mainland China, you can replace https://apt.llvm.org/resolute/ with
# https://mirrors.tuna.tsinghua.edu.cn/llvm-apt/resolute/
sudo apt-get update
sudo apt-get install -y lld-24 clang-24 llvm-24
```

4. **Install Rust nightly (with `rust-src`)**:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --default-toolchain nightly
source "$HOME/.cargo/env"
rustup component add rust-src
```

### 3.3 Build and Load `apfs.ko` for the Running Mainline Linux Kernel

Tablet Ubuntu runs a mainline 7.4 kernel with `CONFIG_DEBUG_INFO_BTF_MODULES` enabled. With `pahole` installed above, build `apfs.ko` from upstream `linux-apfs/linux-apfs-rw` against your exact running kernel ABI:

```bash
# Verify kernel headers exist for the running kernel
ls -d /lib/modules/$(uname -r)/build

mkdir -p ~/work/deps && cd ~/work/deps
git clone https://github.com/linux-apfs/linux-apfs-rw.git
cd linux-apfs-rw
make -j"$(nproc)" KERNELRELEASE="$(uname -r)"
sudo mkdir -p /lib/modules/$(uname -r)/extra
sudo cp apfs.ko /lib/modules/$(uname -r)/extra/
sudo depmod -a
sudo modprobe apfs

# Verify: apfs must appear in lsmod and /sbin/mkapfs must exist
lsmod | grep ^apfs
which mkapfs
```

### 3.4 Zero-Apple-ID `MacOSX.sdk` Extraction (Direct from Apple Public Software Update CDN)

No Apple Developer login and no manual `.dmg` download required — fetch the standalone SDK `.pkg` (~62 MB) directly from Apple's public CDN and extract it to `/opt/unixnu-linux/sdks/`:

```bash
cd ~/work/Snapdragon8Elite-Hackintosh
sudo mkdir -p /opt/unixnu-linux/sdks
sudo chown -R "$USER:$USER" /opt/unixnu-linux

# Automatically fetch and extract MacOSX.sdk from Apple's public CDN
python3 tooling/linux/extract-macos-sdk.py \
  --fetch-apple-cdn \
  --out /opt/unixnu-linux/sdks

# Verify SDK symlink and version
ls -la /opt/unixnu-linux/sdks/MacOSX.sdk
```

### 3.5 Build the `/opt/unixnu-linux` Cross-Toolchain & Save Persistent Environment Variables

1. Run the one-step toolchain setup script (~14–18 minutes on the tablet's 8-core ARM64 CPU; builds `ipsw`, `lzfse`, `mig`, `iig`, and Darwin `clang`/`ld` wrappers):

```bash
cd ~/work/Snapdragon8Elite-Hackintosh
bash tooling/linux/install-host-deps.sh --toolchain
```

2. **(Strongly recommended for 8 GB / 12 GB devices only) Create a build swapfile to prevent LLVM / XNU link OOM**:

```bash
# 16G recommended for 8 GB devices; 8G for 12 GB devices; skip on 16 GB / 24 GB devices
SWAP_FILE="$HOME/swapfile"
sudo fallocate -l 16G "$SWAP_FILE"
sudo chmod 600 "$SWAP_FILE"
sudo mkswap "$SWAP_FILE"
sudo swapon "$SWAP_FILE"
free -h
```

3. Write persistent environment settings to `~/.config/piano/env` (**adjust RAM tier and display panel lines for your device**) and source it from `~/.bashrc`:

```bash
mkdir -p ~/.config/piano
cat > ~/.config/piano/env <<'EOF'
export UNIXNU_TOOLCHAIN=/opt/unixnu-linux
export MACOS_SDK=/opt/unixnu-linux/sdks/MacOSX.sdk

# ── Pick one matching your tablet's RAM (24G / 16G / 12G / 8G) ──
# 24 GB: PIANO_RAM_GB=24, JOBS=8 (default)
# 16 GB: PIANO_RAM_GB=16, JOBS=8
# 12 GB: PIANO_RAM_GB=12, JOBS=6
#  8 GB: uncomment PIANO_RAM_WINDOW below with your measured value (e.g. 0x100000000), JOBS=4
export PIANO_RAM_GB=24
export PIANO_EXTRA_RAM=1
# export PIANO_RAM_WINDOW=0x100000000   # 8 GB devices only (see Section 6.3 for measurement)
# export JOBS=4                         # 4 for 8 GB; 6 for 12 GB; omit for 16G/24G

export PIANO_TOUCH_INVERT_Y=1           # 1 for BOE panels; 0 for non-BOE panels
export PIANO_TOUCH_CALIBRATION=/etc/piano/thp-calibration.json   # Extracted in Section 1.4 (eliminates BOE drag jitter)
export PATH="$HOME/.cargo/bin:/opt/unixnu-linux/bin:$PATH"
EOF

grep -q '.config/piano/env' ~/.bashrc || echo 'source "$HOME/.config/piano/env"' >> ~/.bashrc
source ~/.config/piano/env
```

4. Run the host environment self-check (must be all green):

```bash
cd ~/work/Snapdragon8Elite-Hackintosh
bash tooling/linux/install-host-deps.sh --check
bash tools/doctor.sh --mode build
```

**✅ Chapter 3 Acceptance Assertions**:
- `lsmod | grep ^apfs` returns a match and `which mkapfs` returns a valid path;
- `lld-24 --version`, `ipsw version`, `lzfse -h`, and `ls /opt/unixnu-linux/sdks/MacOSX.sdk/SDKSettings.json` all succeed;
- Both `tooling/linux/install-host-deps.sh --check` and `tools/doctor.sh --mode build` exit with code `0`.

---

## Chapter 4: 100% Pure-Linux Build & Flash of the macOS 27.3 System Volume (`root.img`)

### 4.1 Prepare Per-Device Unique 3-Codes & Wireless / Hardware Inputs

```bash
cd ~/work/Snapdragon8Elite-Hackintosh

# 1. Generate unique per-device Apple 3-codes (MLB / Serial / ROM / UUID), saved to gitignored config/machine.env
python3 tools/gen-identity.py --out config/machine.env

# 2. Copy device Bluetooth MAC (injected in Chapter 6 into ADT /chosen:mac-address-bluetooth0 for Bluetooth & AirDrop)
mkdir -p private
cp /etc/piano/bluetooth-address private/bluetooth-address

# 3. Extract the tablet's Linux DTB & camera sensor table, and stage GPU/touch/keyboard/audio/video firmware
python3 tooling/repro/boot-dtb.py <boot-ram-maintenance.img> out/inputs/piano-boot.dtb
python3 tooling/k27/stage-piano-gpu-firmware.py --source <device-firmware-dir> --auto-pins
```

### 4.2 Fetch & Decrypt macOS 27.3 (`26C5035r`) IPSW and Build `systemos.img` & `root.img`

The pure-Linux orchestrator `tooling/linux/build-all-linux.sh` runs each stage in order. Start with `inputs`, `systemos`, `seed`, and `root` (first download + decrypt takes ~15–25 minutes depending on network speed):

```bash
cd ~/work/Snapdragon8Elite-Hackintosh
source ~/.config/piano/env

# 1. Fetch and decrypt macOS 27.3 (26C5035r) IPSW & KernelCache
bash tooling/linux/build-all-linux.sh inputs

# 2. Build SystemOS APFS image purely on Linux (10 GiB)
bash tooling/linux/build-all-linux.sh systemos

# 3. Build initial base Data seed, full root.img (~25.2 GB), and standalone TrustCache
GPT_DEVICE=/dev/sda K273_ROOT_PART=macos \
  bash tooling/linux/build-all-linux.sh seed root
```

### 4.3 Write `root.img` to the `macos` Partition with Bit-Exact SHA-256 Readback Verification

> **⚠️ AI Agent Checkpoint 4**: Before writing to `/dev/disk/by-partlabel/macos`, print `lsblk -o NAME,PARTLABEL,SIZE /dev/disk/by-partlabel/macos` and obtain explicit user confirmation.

```bash
ROOT_IMG=out/inputs/k273/root/root.img
TARGET_DEV=/dev/disk/by-partlabel/macos

# 1. Confirm target partition is correct and unmounted
lsblk -o NAME,PARTLABEL,SIZE,MOUNTPOINT "$TARGET_DEV"

# 2. Compute source image size and SHA-256
ROOT_BYTES=$(stat -c %s "$ROOT_IMG")
SRC_SHA=$(sha256sum "$ROOT_IMG" | awk '{print $1}')
echo "Source root.img: ${ROOT_BYTES} bytes, SHA256=${SRC_SHA}"

# 3. Write sequentially to the start of the macos partition (4 MiB blocks)
sudo dd if="$ROOT_IMG" of="$TARGET_DEV" bs=4M conv=fsync status=progress

# 4. Read back exact byte count from partition for bit-exact SHA-256 verification
DST_SHA=$(sudo head -c "$ROOT_BYTES" "$TARGET_DEV" | sha256sum | awk '{print $1}')
echo "Verify readback: SHA256=${DST_SHA}"
test "$SRC_SHA" = "$DST_SHA" && echo "PASS: root.img bit-exact match!"
```

> **Space reclamation tip**: Once `PASS: root.img bit-exact match!` is confirmed, if `/home` is tight on space, you may safely remove the large `out/inputs/k273/root/root.img` and decrypted intermediate DMGs (keep `kc273-mac17j.bin`, `kc273-vma2.bin`, and `trustcache`), immediately freeing ~`34 GiB`.

**✅ Chapter 4 Acceptance Assertions**:
- `SRC_SHA == DST_SHA` bit-exact match;
- `out/inputs/k273/26C5035r/` contains intact `kc273-mac17j.bin` and `kc273-vma2.bin`;
- `config/machine.env` and `private/bluetooth-address` are in place.

---

## Chapter 5: 100% Pure-Linux Build of Kernel, UEFI FD, Native Drivers & Native Metal V2

Build all four core subsystems sequentially inside tablet Ubuntu via `build-all-linux.sh`:

```bash
cd ~/work/Snapdragon8Elite-Hackintosh
source ~/.config/piano/env

# 1. Build native XNU 27.3 kernel (~8–12 minutes)
bash tooling/linux/build-all-linux.sh kernel

# 2. Build UEFI DarwinBoot FD (matches 24G/16G/12G memory windows, ~2–3 minutes)
bash tooling/linux/build-all-linux.sh fd

# 3. Build all 27 native kexts (GPU/DPU/touch+BOE cal/keyboard/audio/video/Wi-Fi/BT/power/sensors)
bash tooling/linux/build-all-linux.sh kexts

# 4. Build and 4K AMFI-sign NativeAdrenoMetalV2.bundle (native Metal GPU acceleration)
bash tooling/linux/build-all-linux.sh metal
```

**✅ Chapter 5 Acceptance Assertions**:
- XNU 27.3 kernel, UEFI FD, all 27 native `.kext`s (with BOE touch calibration), and `NativeAdrenoMetalV2.bundle` compile with zero errors;
- `NativeAdrenoMetalV2.bundle` is 4K Mach-O signed with a valid `CDHash`.

---

## Chapter 6: 3-Code ADT, Large Persistent Data Volume, 6/6 Hard Gates & RAM Image Packing

### 6.1 Two Data Volume Modes

| Mode | `PIANO_DATA_PERSIST` | Use Case |
|---|---|---|
| **Volatile first-boot test** | `0` | Initial bring-up & triage; nothing persists across reboots, 100% zero risk |
| **Large persistent Data volume (recommended daily)** | `2` | Writes to the `PersistOverlay` window at the tail of the `macos` partition (e.g., **680 GiB** on 1 TB devices); preserves all apps, accounts, and files across reboots |

### 6.2 Plan the Persistent Data Volume & Pin the Read-Only Base Seed

`--auto-data` dynamically computes the maximum safe integer GiB from your tablet's actual `macos` partition size (reserving `--root-bytes`, default 26 GiB, for the system volume plus 2 GiB tail reserve; fails closed if less than 12 GiB is available; works across 256 GB / 512 GB / 1 TB and any layout including Windows, or override manually with `--data-gib <N>`):

```bash
cd ~/work/Snapdragon8Elite-Hackintosh
source ~/.config/piano/env

# 1. Read-only GPT inspection: compute max safe Data size and zero-overlap data-store-lba (never hardcode!)
python3 tooling/linux/gpt-layout.py --device /dev/sda --partition macos --auto-data --shell-env > out/gpt-plan.env && source out/gpt-plan.env

# 2. Create sparse APFS Data seed of the planned size (sparse-packed; only takes tens of MiB in the boot image)
sudo bash tooling/userland/make-k273-data-seed-linux.sh out/inputs/k273/26C5035r/141-22233-021.dmg out/inputs/k273/root/scratch-data.img "$PIANO_DATA_SIZE_MIB"

# 3. Pin the immutable base seed — future kernel/driver upgrades reuse this same seed without wiping user data
PIANO_DATA_STORE_RELAYOUT=1 python3 tooling/persist/base-seed.py pin --seed out/inputs/k273/root/scratch-data.img --trust out/inputs/k273/root/kernel.macho.trustcache

# 4. Save persistence parameters to ~/.config/piano/env so future image rebuilds inherit them automatically
cat >> ~/.config/piano/env <<EOF
export PIANO_DATA_PERSIST=2
export PIANO_DATA_STORE_LBA=${PIANO_DATA_STORE_LBA}
export PIANO_MACOS_PART_LAST=${PIANO_MACOS_PART_LAST}
export PIANO_FW_ADDON=1
EOF
source ~/.config/piano/env
```

### 6.3 Stage Userland + Link KC + Inject 3-Code / Bluetooth / RAM-Window ADT + Pack 120 Hz RAM Image

> Key native feature flags (wired automatically by the packing pipeline):
> - `--profile configs/profiles/piano-120hz-v2.toml` (120 Hz native zero-copy display)
> - `PIANO_EXTRA_RAM=1` / `--extra-ram` (reclaims fragmented low RAM into a dedicated GPU Tier pool; recommended on all RAM tiers; yields ~802 MiB GPU pool on 24 GB models)
> - `--bt-address-file private/bluetooth-address` (injects `/chosen:mac-address-bluetooth0` for Bluetooth & AirDrop)
> - `PIANO_FW_ADDON=1` (bundles full peripheral and audio/video firmware addon layer)
> - `build-all-linux.sh image` automatically runs the `parity` step (`tooling/linux/stage-full-parity-linux.sh`) to bundle the Bluetooth Path 1 runtime, Dynamic Island overlay, and front + rear cameras (`PianoCamera.app` + `camera-sysextd` overlay, zero Apple developer certificate required); tablet-side `install.sh` automatically sets `chown -R root:wheel` + `chflags -R restricted` on `/Library/GPUBundles` so it works out of the box (required by XNU 0078 GPU bundle sandbox allowlist)

#### Case A: 24 GB / 16 GB / 12 GB Models (Standard One-Step Pack)

Set `PIANO_RAM_GB` (`24` / `16` / `12`) to match your device and pack directly:

```bash
cd ~/work/Snapdragon8Elite-Hackintosh
source ~/.config/piano/env

# 1. Stage userland daemons + Native Metal V2 + link KC + build 3-code ADT for your RAM tier + pack 120 Hz RAM image
PIANO_RAM_GB="${PIANO_RAM_GB}" \
PIANO_EXTRA_RAM=1 \
PIANO_DATA_PERSIST=2 \
PIANO_DATA_STORE_LBA="$PIANO_DATA_STORE_LBA" \
PIANO_FW_ADDON=1 \
  bash tooling/linux/build-all-linux.sh image

# 2. Run all 6/6 binary hard gates (including Gate 3 SQE firmware check and Gate 6A/6B ADT integrity checks)
bash tooling/linux/build-all-linux.sh gates
```

> **ADT window mapping per tier**:
> - `PIANO_RAM_GB=24` → expands DTB `/memory` to `0x540000000` and sets `0x53fe00000` (21 GiB - 2 MiB);
> - `PIANO_RAM_GB=16` → uses default `0x33fe00000` (13 GiB - 2 MiB);
> - `PIANO_RAM_GB=12` → sets `0x23fe00000` (9 GiB - 2 MiB) or conservative `0x200000000` (8 GiB).

#### Case B: 8 GB Models (Measure Contiguous RAM and Pass `--ram-window` Explicitly)

Because 8 GB models have less than 8 GiB of contiguous physical RAM above `0x8c0000000`, they cannot use the 12G/16G/24G defaults. Configure in three steps:

```bash
cd ~/work/Snapdragon8Elite-Hackintosh
source ~/.config/piano/env

# 1. Measure actual contiguous System RAM above 0x8c0000000 on your device
sudo grep -i 'System RAM' /proc/iomem
# Example: if you see 880000000-9ffffffff (6 GiB total, so 0x8c0000000..0xa00000000 = 5 GiB),
#          the max safe window is 0x13fe00000 (5 GiB - 2 MiB);
#          if contiguous RAM is between 4–5 GiB or for the safest first boot, use 0x100000000 (4 GiB).

# 2. Pack the 120 Hz RAM image with an explicit 2 MiB-aligned PIANO_RAM_WINDOW + PIANO_EXTRA_RAM=1
PIANO_RAM_WINDOW=0x100000000 \
PIANO_EXTRA_RAM=1 \
PIANO_DATA_PERSIST=2 \
PIANO_DATA_STORE_LBA="$PIANO_DATA_STORE_LBA" \
PIANO_FW_ADDON=1 \
PIANO_PROFILE=configs/profiles/piano-120hz-v2.toml \
PIANO_METAL_V2_BUNDLE="$PWD/metal-v2/build-bundle/NativeAdrenoMetalV2.bundle" \
  bash tooling/k273/build-k273-image.sh

# 3. Run the same 6/6 binary hard gates
bash tooling/linux/build-all-linux.sh gates
```

> **Tip (8 GB tuning)**: Once `0x100000000` (4 GiB) boots cleanly to the desktop and your `/proc/iomem` confirms a full 5 GiB contiguous region above `0x8c0000000`, simply change `PIANO_RAM_WINDOW` to `0x13fe00000` (5 GiB - 2 MiB) and re-run steps 2–3 (~1 minute, no kernel or kext rebuild needed) to gain ~1 GiB of usable RAM.

**✅ Chapter 6 Acceptance Assertions**:
- `tools/check-kc-gates.py` reports **6/6 PASS**;
- `out/ram/` contains `boot-piano-macos-ram-A-bundled.img` and `SHA256SUMS`; record its SHA-256 digest:

```bash
sha256sum out/ram/boot-piano-macos-ram-A-bundled.img
```

---

## Chapter 7: Pull Image to Host, `fastboot boot` to Desktop & Triple-Boot Switching / Rollback

### 7.1 Pull the RAM Boot Image to Your Host PC and Verify SHA-256

Run on your **host PC** (the only macOS-related step requiring the host PC):

```bash
mkdir -p "$WORK_DIR/out-ram"
scp <LINUX_USER>@<TABLET_IP>:~/work/Snapdragon8Elite-Hackintosh/out/ram/boot-piano-macos-ram-A-bundled.img \
  "$WORK_DIR/out-ram/"

# Verify 100% SHA-256 match with the tablet copy
shasum -a 256 "$WORK_DIR/out-ram/boot-piano-macos-ram-A-bundled.img"
```

### 7.2 RAM-Boot macOS 27.3 (NEVER `fastboot flash`)

1. Reboot the tablet into Fastboot mode (`sudo reboot bootloader` in Ubuntu, or power off and hold **Volume Down + Power**).
2. RAM-boot from your host PC:

```bash
fastboot devices
fastboot boot "$WORK_DIR/out-ram/boot-piano-macos-ram-A-bundled.img"
```

3. Wait for UniXNU boot UI → Apple progress bar → macOS 27.3 login screen (first boot initializing the persistent Data volume takes ~60–90 seconds; subsequent boots take ~25–35 seconds).
4. Log in with the default public seed account:
   - Username: `piano`
   - Password: `piano123456` (change this password immediately in System Settings after logging in)

### 7.3 Post-Boot Desktop Verification Checklist

Open **Terminal** in macOS 27.3 and verify each subsystem:

```bash
# 1. Verify OS version and mounted persistent Data volume (680 GiB or your configured size)
sw_vers
df -h /System/Volumes/Data

# 2. Verify PersistOverlay state (expect persist=2, state=3, errors=0)
sysctl machdep.piano_persist 2>/dev/null || ioreg -l | grep -i piano_data

# 3. Verify 24 GB / 16 GB GPU Tier memory pool (24 GB should show state=ready and ~802 MiB)
sysctl machdep.piano_gpu_tier

# 4. Verify native 120 Hz zero-copy display refresh rate & copy count (copies=0)
sysctl machdep.piano_dpu 2>/dev/null || system_profiler SPDisplaysDataType

# 5. Verify Bluetooth MAC injection and BT readiness
ioreg -p IODeviceTree -n chosen -l | grep mac-address-bluetooth0
sysctl machdep.piano_bt_lerdy

# 6. Verify GPU bundle restricted flag (required for XNU 0078 sandbox mmap; must show restricted)
ls -ldO /Library/GPUBundles/NativeAdrenoMetalV2.bundle
```

| Verification Item | Expected Result |
|---|---|
| Persistent Data volume | `/System/Volumes/Data` matches planned size (e.g., `680 GiB`), and newly created files persist across reboots |
| Display & touch | Smooth 120 Hz rendering, zero frame drops, no corrupted icons, correct touch orientation (not inverted on BOE), working external keyboard/trackpad |
| GPU hardware acceleration | `machdep.piano_gpu_tier` reports `state=ready`, Native Metal V2 active |
| Wireless & ecosystem | Wi-Fi, Bluetooth, and AirDrop all detected and working |
| Dynamic Island | Dynamic Island overlay renders properly and auto-hides when idle |
| Magnetic keyboard trackpad (MT2) | Multi-touch and gestures work on the MT2 magnetic keyboard trackpad |
| Native app icons | Native app icons render cleanly (no white boxes or corruption) |
| GPU bundle `restricted` flag | `ls -ldO /Library/GPUBundles/NativeAdrenoMetalV2.bundle` shows `restricted` |
| Front camera (Photo Booth / QuickTime) | `PianoCamera.app` + `camera-sysextd` overlay are pre-baked in the Data seed (zero Apple dev cert); front camera selectable and working in Photo Booth and QuickTime |
| Rear camera (Photo Booth / QuickTime) | Rear camera selectable and working in Photo Booth and QuickTime; selection persists across reboots (`piano-camera-default` keeps front as default) |

### 7.4 Daily Triple-Boot Switching & Restoring Stock Android

| Action | How |
|---|---|
| **Daily cold boot into Ubuntu 26.04** | Press Power normally (Slot A defaults to Ubuntu) |
| **Boot macOS 27.3** | Enter Fastboot (`sudo reboot bootloader` in Ubuntu) → run `fastboot boot boot-piano-macos-ram-A-bundled.img` on host PC |
| **Switch from Ubuntu back to stock Android** | Run `sudo piano-boot-switch to-android --reboot` in Ubuntu |
| **Upgrading macOS kernel / drivers later (Important!)** | (1) In tablet Ubuntu, pull latest code and re-run Chapters 5–6 (**keep your pinned `PIANO_DATA_PERSIST=2` and base seed in `~/.config/piano/env` untouched**), producing a new `out/userland/userland-update.tar` and RAM image; (2) **REQUIRED BEFORE BOOTING NEW IMAGE**: boot into your currently working macOS first, copy `userland-update.tar` over, and run `tar -xf userland-update.tar && sudo sh apply-update.sh` (updates `NativeAdrenoMetalV2` to match the new KC TrustCache and auto-heals `Wi-Fi → en0`); (3) Reboot to Fastboot and run `fastboot boot <new-image>` — all personal data is preserved. If you forgot step (2) and stalled on the Apple progress bar, connect over the USB serial root shell, run `sudo sh apply-update.sh`, and reboot |
| **Full uninstall & restore stock single-OS Android** | Boot `boot-ram-maintenance.img` and restore your Chapter 1 stock `boot` / `vendor_boot` / `init_boot` / `dtbo` / `vbmeta` and original 6 LUN GPTs for a 100% stock restore (or follow [Restore Stock Android](restore-android.md)) |

---

## Chapter 8: Pure UniXNU ESP Multi-OS Menu (`tooling/linux/deploy-esp-multiboot.py`, Auto-Detect 3/4-OS)

> No need to `fastboot boot` every time: deploy the 27.3 payload into `EFI/UniXNU/` on the tablet's ESP so the patched UniXNU UEFI FD (`firmware/patches/unixnu/0003-UniXNULib-piano-boot-flag-menu-actions.patch`) presents a native menu switching directly between **macOS / HyperOS / Linux / Windows (auto-detected) / Fastboot**.

### 8.1 Read-Only Partition Planning Wizard (Auto-Adapts to 256 GB / 512 GB / 1 TB)

```bash
# 100% read-only; never modifies GPT or writes to any block device:
python3 tooling/linux/gpt-layout.py --device /dev/sda --wizard
# Prints recommended 3/4-OS partition layout (256 GB recommends 3-OS and warns 4-OS is tight; 512 GB / 1 TB support 4-OS)
```

### 8.2 One-Step Deployment (Pure Python, Zero Third-Party Deps, Auto-Detects LBA / Linux / Windows)

```bash
# Prerequisite: Chapters 4–6 KC/ADT built, and full-parity userland staged
# (bash tooling/linux/stage-full-parity-linux.sh -> out/userland/full-parity/)
python3 tooling/linux/deploy-esp-multiboot.py \
  --esp-mount /boot/efi \
  --gpt-device /dev/sda \
  --kc out/k273/kc-k273-native.bin \
  --adt out/adt/piano.adt \
  --trust out/userland/full-parity/kernel.macho.trustcache \
  --seed out/userland/full-parity/scratch-data.img \
  --firmware-dir out/firmware
# Optional explicit overrides: --root-part macos, --data-store-lba "$PIANO_DATA_STORE_LBA", --linux-root sunuefi_root,
#                              --windows-efi '\EFI\Microsoft\Boot\bootmgfw.efi' or --no-windows, --keep-prev, --logo-bmp <bmp>, --dry-run
```

### 8.3 Deployer Guarantees

- Never touches `EFI/Microsoft`, `EFI/systemd`, `EFI/ubuntu`, `EFI/debian`, or `loader/` (all writes stay strictly under `EFI/UniXNU/`);
- Case-insensitively auto-detects `EFI/Microsoft/Boot/bootmgfw.efi` on the ESP and adds a `windows` entry (`type = "efi"`), which can be disabled with `--no-windows`;
- Auto-detects `vmlinuz` + `*.dtb` + optional `initrd`/`initrd.img` in priority order: `EFI/UniXNU/Linux-yz/` → `Linux-yz/` → `EFI/linux/` → `Linux/`;
- Calls `gpt-layout.py` read-only via `--gpt-device` (or offline `--gpt-file`) to auto-populate `root-part`, `data-store-lba`, and `linux-root` (priority: `sunuefi_root` → `linux_rootfs` → `linux_data`); explicit flags always override auto-detected values;
- Automatically backs up `unixnu.toml` to `unixnu.toml.bak-<timestamp>` before writing; every payload is written via atomic temp file + SHA-256 readback verification;
- Menu order: `macos` (default) → (optional `macos-prev` rollback) → `android` (HyperOS) → (optional `linux`) → (optional `windows`) → `fastboot` (Reboot to Bootloader);
- Zero hardcoded 3-codes or LBAs: if neither `--gpt-*` nor `--data-store-lba` is passed, it stays safely in volatile `data-persist=0` mode.

### 8.4 Menu Actions & Boot Flags

The `android` entry triggers the FD's `PianoBootFlag` menu action to write the boot flag at SID 0 SDAM `0x7100` offset `0x49` (one-shot boot into HyperOS; next reboot returns to macOS by default); the combined `boot_a` selector consumes this flag before UEFI. Holding Volume Down enters ABL fastboot directly (built into the FD, no menu entry needed).

---

## Appendix: AI Agent Checkpoints & Privacy Rules

When an AI Agent assists a user through this guide, it must strictly enforce these five rules:

1. **Four mandatory human confirmation gates**: Pause and display target device, partition, and hash details — waiting for explicit user confirmation — before any of these irreversible or disk-writing operations:
   - Gate 1: Writing the new GPT partition table (Section 2.1)
   - Gate 2: Flashing `linux_rootfs` and formatting `linux_data` (Section 2.2)
   - Gate 3: Committing Ubuntu to Slot A via `piano-boot-switch to-ubuntu --reboot` (Section 2.3)
   - Gate 4: Writing `root.img` to `/dev/disk/by-partlabel/macos` (Section 4.3)
2. **Never `fastboot flash` a macOS image**: Always use `fastboot boot` only for macOS boot images.
3. **Zero cross-host build boundary violations**: All XNU / UEFI / Kext / Metal V2 / APFS / KC / ADT build steps run only on tablet Ubuntu (or a Linux build host) — never compile or mount APFS seed images on a macOS host PC.
4. **No boot without gates passing**: Every newly packed macOS RAM image must pass `tools/check-kc-gates.py` **6/6 PASS** on Linux and match SHA-256 after pulling to the host before running `fastboot boot`.
5. **Zero privacy leaks**: Never commit `$WORK_DIR/backup/`, `$WORK_DIR/device-private/`, `config/machine.env`, `private/bluetooth-address`, real serial numbers, real MAC addresses, or personal credentials to any public repository, issue, or log.
