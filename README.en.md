<p align="center">
  <img src="docs/assets/header.webp" alt="Snapdragon8Elite-Hackintosh" width="100%">
</p>

<h1 align="center">Snapdragon8Elite-Hackintosh</h1>

<p align="center">
  <b>Boot macOS 27 straight from UEFI on a Snapdragon 8 Elite tablet</b><br>
  Xiaomi Pad 8 Pro · SM8750 · 8-core Oryon · Adreno 830 · macOS 27.3 (26C5035r)
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SoC-SM8750%20Snapdragon%208%20Elite-111827?style=flat-square" alt="SM8750">
  <img src="https://img.shields.io/badge/GPU-Adreno%20830%20Metal-b45309?style=flat-square" alt="Adreno 830 Metal">
  <img src="https://img.shields.io/badge/macOS-27.3%20(26C5035r)-1f2937?style=flat-square" alt="macOS 27.3">
  <img src="https://img.shields.io/badge/Display-120%20%2F%20144%20Hz-0f766e?style=flat-square" alt="120 / 144 Hz">
  <img src="https://img.shields.io/badge/License-MIT-374151?style=flat-square" alt="MIT License">
</p>

<p align="center">
  <a href="README.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>English</b>
</p>

<p align="center">
  <a href="docs/en/install.md">Install guide</a> ·
  <a href="docs/en/build-and-install.md">Build &amp; install walkthrough</a> ·
  <a href="docs/en/restore-android.md">Restore stock Android (no 9008)</a> ·
  <a href="docs/en/benchmarks.md">Benchmarks</a> ·
  <a href="docs/reproducible-build/PLAN.md">Reproducible build</a> ·
  <a href="CONTRIBUTING.en.md">Contributing</a>
</p>

> [!IMPORTANT]
> **Mainline native zero-translation Metal (TurnipMetal) is temporarily on hold and remains under active development.**

> Building from scratch? Start with the [Build Guide](docs/BUILD-GUIDE.md) or the step-by-step [Build & Install Walkthrough](docs/en/build-and-install.md).

> Running into trouble? See the [Troubleshooting Guide](docs/en/troubleshooting.md). Need to return to a stock single-Android partition layout without EDL/9008? See [Restore Stock Android](docs/en/restore-android.md).

---

> [!WARNING]
> This project is still experimental and is provided as is. A failed flash or boot can leave your device temporarily unbootable or damage your data, so back up first and only try it on a device you can afford to risk. This is independent, non-profit, open-source community work with no official connection to Apple, Qualcomm or Xiaomi. The repository contains no Apple system files and no Qualcomm or Xiaomi firmware.

| Graphical One-Click Installer | Everyday Ecosystem | Safe Testing & Multi-Boot |
| --- | --- | --- |
| `1.0.0-rc Spinning Earth`: 60 FPS dual-icon Silk boot + touch UI + WCN7860 Wi-Fi 7 + auto clock sync & CN mirrors | 120 / 144 Hz display, side fingerprint & Face ID, Wi-Fi 7, full Bluetooth, AirDrop, fast charging & deep sleep | Zero-write `fastboot boot` testing + UniXNU multi-OS switching (macOS / HyperOS / Linux / Fastboot) |

## Architecture & Boot Chain

```text
fastboot boot (testing)  ──► RAM image (UEFI FD + k27 kernel + ADT + payload)
                              │
                              ▼
                         DarwinBoot ──► XNU (EL1) + native drivers

Disk install            ──► ABL → BootShim + UniXNU FD → boot menu (unixnu.toml)
                              │
                              ▼
                         ESP partition payload ──► DarwinBoot ──► XNU (EL1) + native drivers
```

Zero-translation pipeline comparison:

```text
This project: Metal (AIR) → NIR → IR3 → PM4 → Adreno 830      Zero Vulkan / Turnip overhead
Traditional:  Metal → Vulkan / Turnip → IR3 → PM4 → Adreno 830  Translation-layer overhead
```

The kernel is the k27 port of Apple's open-source XNU (xnu-12377 + patches), maintained standalone in this repository under `k27/`, with SM8750 / Adreno 830 upstream reference from `yzddmr6/onepluspad-2pro-macos` (OnePlus Pad 2 Pro). All Xiaomi Pad 8 Pro native drivers, the Native Metal V2 zero-translation GPU path (AIR → NIR → IR3 → PM4), BO/fence closure, full Bluetooth, and multi-OS switching are maintained in this single repository, and all kexts are linked into a Kernel Collection together with the kexts shipped with macOS 27.3.

## Benchmarks

Measured on the same Xiaomi Pad 8 Pro (Geekbench 7):

| Test | macOS 27.3 (native zero-translation) | Same-device reference (Debian / Windows) | Notes & comparison |
| --- | ---: | ---: | --- |
| CPU single-core | **2,479** | Debian `2,639` / Windows `2,350` | **93.9%** of same-device Debian (fix13 measured log) |
| CPU multi-core | **8,717** | Debian `9,326` / Windows `9,000` | **93.5%** of same-device Debian (fix13 measured log) |
| GPU Metal | **12,095** | Windows `18,800` (documentation reference) | **100% native zero-translation**; fix13 was `12,022` (11/11 subtests passed) |

The historical translation-path peak was 14,387; mainline native zero-translation Metal (TurnipMetal) is temporarily on hold and remains under active development. Scores will be re-run on the final release. Methodology and per-version optimization notes are in [Benchmarks](docs/en/benchmarks.md).

## Hardware Support & Roadmap

| Subsystem / Feature | Status | Notes |
| --- | :---: | --- |
| **CPU** · Oryon 8-core | ✅ | Full SMP with stock-aligned frequency curve and thermal throttling |
| **Memory** · 8 / 12 / 16 / 24 GB | ✅ | Automatic memory discovery (22.99 GiB usable measured on 24 GB) |
| **GPU** · Adreno 830 | ✅ | Desktop compositing, liquid & dynamic wallpapers (mainline native zero-translation temporarily on hold; under active development) |
| **NPU / ANE** · Hexagon V79 | ✅ | Hexagon V79 NPU & Apple Neural Engine with Live Text and Copy Subject |
| **Display** · Built-in 120 / 144 Hz | ✅ | **120 Hz / 144 Hz** high refresh rate, native HiDPI scaling, Night Shift, screenshots, System Settings auto-brightness |
| **Storage** · UFS 4.0 / APFS | ✅ | Native UFS 4.0 storage and persistent APFS system installation |
| **Input** · Touchscreen | ✅ | Native multi-touch gestures (tap, long-press, scroll, pinch zoom, rotate, palm rejection) and screen rotation |
| **Input** · Keyboard cover / trackpad | ✅ | Native keyboard and smooth trackpad (login window and boot menu) |
| **Input** · Physical buttons | ✅ | Tablet power (short-press lock / long-press shutdown) and volume keys enabled by default (`piano-input=1`) |
| **Network** · Wi-Fi 7 (WCN7860) | ✅ | Bound to `en0`, auto-connect on boot, toggle control, auto-reconnect |
| **Wireless** · Bluetooth | ✅ | Keyboards, mice/trackpads, headphones/speakers audio, phone pairing |
| **Ecosystem** · AirDrop / Handoff | ✅ | Bidirectional AirDrop, Handoff and Apple ecosystem features |
| **Audio** · Speakers / microphone | ✅ | Stock Dolby speakers, built-in microphone with noise reduction and full-duplex audio |
| **Power** · Battery & charging | ✅ | Fast-charge management (HyperOS 4 67W MiPPS / PPS), battery/charging status, and 80% charge limit |
| **Imaging** · Camera | ✅ | Front & rear 1080p30 (Spectra TFE 980) + rear autofocus, Photo Booth live preview and video recording |
| **Biometrics** · Fingerprint (Touch ID) | ✅ | Side power-button fingerprint unlock (lock screen unlock, `sudo` auth, zero-step automatic extraction; native "Touch ID & Password" System Settings integration finishing live verification) |
| **Biometrics** · Face ID | ✅ | `1.0.0-rc` preinstalls [RecognizeMe-piano](https://github.com/mccding/RecognizeMe-piano) (`RecognizeMe.app`, GPL-3.0 open source) + `PianoIslandFaceID.app` (closed-source prebuilt Dynamic Island animation) + login autostart; grant permissions and enroll on first boot |
| **Media** · Hardware video decode | ✅ | H.264 / HEVC / VP9 / AV1 hardware decoding in Safari, QuickTime, and Chrome |
| **Media** · Hardware video encode | ✅ | H.264 / HEVC hardware encoding (Iris VPU / VideoToolbox) |
| **Browser** · GPU acceleration | ✅ | Native WebGL 2 and WebGPU in Safari / Chrome |
| **Installer** · Graphical one-click installer | ✅ | **`1.0.0-rc Spinning Earth`**: 60 FPS dual-icon Silk boot + touch UI + WCN7860 Wi-Fi 7 + auto clock sync & CN mirror proxy |
| **Boot** · Multi-OS switching | ✅ | UEFI Silk 60 FPS parallax boot menu (macOS / HyperOS / Linux / Fastboot, pogo keyboard and quiet boot) |
| **Desktop & Build** · Tooling | ✅ | System Dynamic Island, default `PianoStatus.app` menu bar monitor (charging protocol / power / system status), and pure-Linux build and install |
| **Peripherals** · USB Host / OTG | ✅ | USB-C 10 Gbps (UASP), external NVMe verified at 584 MB/s read / 695 MB/s write |
| **Apps** · Third-party Metal apps | ✅ | Mainstream third-party Metal apps, graphics software, and games run smoothly |
| **Display** · External display (USB-C DP) | ⏳ | Driver complete; pending live hardware verification |
| **Input** · Auto-rotation | 🔧 | Sensor data working; auto-rotation in progress |
| **Power** · Sleep & wake | ✅ | SM8750 hardware sleep & wake, sleep power optimization, panel cold wake, and `CXSD` / `DDR` deep sleep |
| **Imaging** · FaceTime | ⏳ | Pending hardware verification |

✅ Verified on real hardware · 🔧 In debugging · ⏳ To be verified

Supported scope: Xiaomi Pad 8 Pro · stock ROM OS4.0.0 / OS4.0.5 · 120 Hz / 144 Hz and side fingerprint are supported (native "Touch ID & Password" System Settings integration finishing live verification).

## Quick Start

Full steps are in the **[Installation guide](docs/en/install.md)** (or the full pure-Linux **[Build & Install Walkthrough](docs/en/build-and-install.md)**). To restore the stock single-Android partition layout without EDL/9008, see **[Restore Stock Android](docs/en/restore-android.md)**. Roughly:

```bash
bash tools/doctor.sh
python3 tools/gen-identity.py
python3 tools/install-volatile.py
fastboot boot boot-piano-macos-ram-<variant>.img
```

- [`tools/gen-identity.py`](tools/gen-identity.py) ([direct download](https://github.com/mccding/Snapdragon8Elite-Hackintosh/raw/main/tools/gen-identity.py)): generates serial number, MAC prefix and platform UUID.
- [`tools/install-volatile.py`](tools/install-volatile.py) ([direct download](https://github.com/mccding/Snapdragon8Elite-Hackintosh/raw/main/tools/install-volatile.py)): auto-detects 12 / 16 / 24 GB RAM, verifies SHA-256, and prints the exact `fastboot boot` command.

> [!IMPORTANT]
> Every device must generate its own identity with `gen-identity.py`. Never copy someone else's `config/machine.env`, and never commit your own (it is mode 0600 and excluded by `.gitignore`).

### Before Upgrading: Clean Install vs. Existing Persistent Disk

- **Clean install (first boot or newly built persistent Data volume)**: run `fastboot boot boot-piano-macos-ram-<variant>.img` directly — it boots straight to the desktop with no extra step.
- **Upgrading an existing persistent disk across versions (e.g., `v0.7.6 → v0.7.6.1` — REQUIRED BEFORE BOOTING)**:
  1. **Do NOT `fastboot boot` the new image directly onto an older persistent disk**: the new Kernel Collection's TrustCache enforces the new CDHash for `/Library/GPUBundles/NativeAdrenoMetalV2.bundle` and userland binaries. Booting with stale userland files on disk stalls at the Apple progress bar.
  2. **Apply `userland-update.tar` inside your currently working macOS first**: copy the newly built `out/userland/userland-update.tar` to macOS, extract it, and run:

     ```bash
     tar -xf userland-update.tar
     sudo sh apply-update.sh
     ```

     `apply-update.sh` updates `NativeAdrenoMetalV2`, HiDPI display overrides, the NPU/ANE runtime, the offline-baked camera `sysext-seed`, and userland daemons, and automatically heals `Wi-Fi → en0` under `--live` (~15 s, preserving all Wi-Fi credentials, accounts, and user data).
  3. Reboot into Fastboot and run `fastboot boot <new-image.img>`.
  4. **Recovery if you already booted the new image and stalled on the Apple progress bar**: no wipe or reinstall needed — keep USB connected, open the USB debug serial root shell (e.g., `/dev/cu.usbmodem*` on macOS), run `sudo sh apply-update.sh`, and reboot/re-boot the new image.

### Essential Steps for Full Parity (Userland Update / AirDrop / Hexagon NPU / 4-OS Multi-Boot)

1. **Required on every upgrade/deploy: update userland (`userland-update.tar` + `sudo sh apply-update.sh`)**:
   - Replacing only the kernel or boot image without running `apply-update.sh` misses the 1080p30 camera extension, AirDrop Bluetooth patch, NPU daemon, updated Metal V2 bundle, and removal of obsolete components; extract `userland-update.tar` and run `sudo sh apply-update.sh` in your working macOS before rebooting into the new image.
2. **AirDrop**:
   - Provide your own valid Apple 3-codes (`--serial` / `--mlb` / `--rom`, with `ROM` aligned to the real Wi-Fi/BT adapter identity; the public repository never ships 3-codes);
   - Complete the `parity` step in `tooling/linux/build-all-linux.sh` (extracts and re-signs `bluetoothd` and updates the TrustCache), then boot macOS, run `sudo sh apply-update.sh` from `userland-update.tar`, and reboot.
3. **Hexagon NPU (CDSP / Live Text)**:
   - `build-all-linux.sh` only builds and bundles `piano-npud` and the Hexagon DSP runtime when the build host has a `clang` supporting `--target=hexagon` **and** a `dsp` partition dump extracted from your own tablet (`tooling/cdsp-npu/extract_dsp_ext4.py`, or `PIANO_DSP_IMG` / `PIANO_DSP_DIR`; proprietary Qualcomm firmware is not shipped in this repository);
   - If Hexagon `clang` is missing, the script skips NPU with a notice rather than failing — install the toolchain and supply the `dsp` image, then rebuild.
4. **Offline 4-OS Multi-Boot Menu (Silk 60 FPS: `macOS / HyperOS / Linux / Fastboot`)**:
   - `build-all-linux.sh` defaults to producing a temporary `fastboot boot` RAM image. To boot directly into the 4-entry menu without a host PC:
     1. Run `tooling/switch/pack-selector.py` to combine your stock Android `boot.img` + `firmware/selector` + the new `PIANO.fd` into a dual-boot `boot.img`, and flash it to your active `boot` slot;
     2. Under Linux, mount the FAT32 ESP (e.g. `/boot/efi`) and run `tooling/linux/deploy-esp-multiboot.py` to populate `EFI/UniXNU/` (auto-detects `adopted` memory mode and magnetic keyboard firmware `/lib/firmware/nanosic/piano/MCU_Upgrade.bin`; supports `--data-store-lba`, `--linux-kernel` / `--linux-dtb`, and `--logo-bmp` custom boot logo).
5. **Physical Buttons (Power / Volume+ / Volume-)**:
   - `v0.7.5` enables `piano-input=1` by default in `configs/profiles/piano-120hz-v2.toml` (placed in the `/chosen/piano-boot-args-ram` ADT tail for split-ADT builds, or directly in `unixnu.toml` for non-split builds);
   - Upgrading from an older build without rebuilding the ADT: mount the ESP under Linux, append `piano-input=1` to the `macos` `args` line in `/boot/efi/EFI/UniXNU/unixnu.toml` (keeping the line `< 1024 B`). After booting macOS, verify with `ioreg -r -c PianoInput` and test short-press lock, long-press power, and volume keys.
6. **Face ID (preinstalled by `1.0.0-rc`; standalone GPL-3.0 repo `RecognizeMe-piano`)**:
   - **Out-of-the-box in `1.0.0-rc` (preinstalled by default)**: the one-click installer preinstalls **`RecognizeMe.app`** (Face ID core, GPL-3.0 open source; corresponding source in [RecognizeMe-piano](https://github.com/mccding/RecognizeMe-piano)) + **`PianoIslandFaceID.app`** (custom Dynamic Island unlock animation, standalone closed-source prebuilt add-on) + login autostart. On first desktop boot, simply grant **Camera** and **Accessibility** permissions under System Settings → Privacy & Security and enroll your face under System Settings → Face ID (no separate repository download needed; an uninstall script is retained to revert at any time).
   - **Standalone Download / Legacy Installs (optional)**: download the prebuilt packages from the official release page [RecognizeMe-piano v0.7.5 Release](https://github.com/mccding/RecognizeMe-piano/releases/tag/v0.7.5):

     1. **Face ID Core (required, GPL-3.0 open source)**: download **`RecognizeMe-piano-v0.7.5-arm64.zip`** → unzip and double-click **`install.command`** (enter your login password once) → grant **Camera** and **Accessibility** when prompted under System Settings → Privacy & Security → open System Settings → Face ID and enroll your face to unlock from the lock screen.
     2. **Custom Dynamic Island Unlock Animation (optional, standalone closed-source prebuilt add-on)**: download **`PianoIslandFaceID-v0.7.5-arm64e.zip`** → unzip and double-click **`install.command`** → **no reboot and no ESP changes required**, takes effect on the lock screen immediately (skipping it automatically uses RecognizeMe's built-in animation; double-click **`uninstall.command`** to revert).

   - **Build from Source with Xcode (optional, for developers)**

     Clone the repo with the `AntiSpoofLiveness` submodule and Git LFS model weights, build the `RecognizeMe` and `RecognizeMeSettings` schemes, ad-hoc sign, and install:

     ```bash
     git clone --recurse-submodules -b feat/piano-camera-native-ui https://github.com/mccding/RecognizeMe-piano.git
     cd RecognizeMe-piano && git lfs pull && git submodule foreach git lfs pull
     xcodebuild -project RecognizeMe.xcodeproj -scheme RecognizeMe -configuration Release -arch arm64 \
       -derivedDataPath build CODE_SIGN_IDENTITY="-" CODE_SIGN_REQUIRED=NO CODE_SIGN_ALLOWED=YES \
       ENABLE_HARDENED_RUNTIME=NO ENABLE_ENHANCED_SECURITY=NO AD_HOC_CODE_SIGNING_ALLOWED=YES build
     xcodebuild -project RecognizeMe.xcodeproj -scheme RecognizeMeSettings -configuration Release -arch arm64 \
       -derivedDataPath build CODE_SIGN_IDENTITY="-" CODE_SIGN_REQUIRED=NO CODE_SIGNING_ALLOWED=YES \
       ENABLE_HARDENED_RUNTIME=NO ENABLE_ENHANCED_SECURITY=NO AD_HOC_CODE_SIGNING_ALLOWED=YES build
     codesign --force --deep --sign - --entitlements RecognizeMe/RecognizeMe.entitlements build/Build/Products/Release/RecognizeMe.app
     codesign --force --deep --sign - build/Build/Products/Release/RecognizeMe.prefPane
     ```

     Install to `/Applications/RecognizeMe.app` and `/Library/PreferencePanes/RecognizeMe.prefPane`, grant **Camera** and **Accessibility** in System Settings → Privacy & Security, add `~/Library/LaunchAgents/ryo.RecognizeMe.agent.plist` (`--background`, `LimitLoadToSessionType = Aqua`, `KeepAlive = { Crashed = true }`), then enroll your face in System Settings → Face ID.

`build.sh`, `verify.sh` and the containerized build are in progress — see [docs/reproducible-build/PLAN.md](docs/reproducible-build/PLAN.md).

## Repository Layout

| Path | Contents |
| --- | --- |
| [`tools/`](tools/) | Build and verification tools: `doctor.sh`, `gen-identity.py` ([direct download](https://github.com/mccding/Snapdragon8Elite-Hackintosh/raw/main/tools/gen-identity.py)), `install-volatile.py`, `repro-check.py` ready; `build.sh` / `verify.sh` in progress |
| [`docs/`](docs/) | Documentation: installation guide, benchmarks, reproducible-build plan and evidence |
| [`config/`](config/) | Per-machine config template (`machine.env.example`) |
| [`reviews/`](reviews/) | Review records |
| [`refs/INDEX.md`](refs/INDEX.md) | Pinned upstream reference snapshot index |
| [`drivers/`](drivers/) | Native kext drivers (`NativeUfs`, `PianoA830`, `PianoBluetooth`, etc.) |
| [`metal-v2/`](metal-v2/) | Native Metal V2: PM4 / AIR→IR3 pipeline and FFI |
| [`k27/`](k27/) | k27 kernel patches and ADT tooling |
| [`tooling/`](tooling/) | Persistence, boot image, firmware and KC toolchain |
| [`configs/`](configs/) | Kext order, keep-set and userland manifest |
| [`tools/`](tools/) | Build entry points and gates: `doctor.sh`, `gen-identity.py`, `install-volatile.py`, `repro-check.py`, `check-kc-gates.py` (5 KC/image binary hard gates) |

## Contributing

Feedback goes to [GitHub Issues](https://github.com/mccding/Snapdragon8Elite-Hackintosh/issues) and contributions via pull requests. Every PR must pass `doctor.sh → build.sh → verify.sh`, update `inventory.json`, pass `tools/repro-check.py`, and contain no binaries or personal data; device changes need RAM-boot evidence. See [CONTRIBUTING.en.md](CONTRIBUTING.en.md).

## Credits

| Area | Projects & notes |
| --- | --- |
| **Kernel, boot & toolchain** | [apple-oss-distributions/xnu](https://github.com/apple-oss-distributions/xnu) (Apple open-source XNU) · [Droid-VM/macOS-DroidVM](https://github.com/Droid-VM/macOS-DroidVM) (k27 kernel, KC toolchain, and seed lineage) · [Project-Silicium/Mu-Silicium](https://github.com/Project-Silicium/Mu-Silicium) (UEFI firmware framework) · [UniXNU](https://github.com/UniXNU/UniXNU) (organization: UniXNU, NativeMetal, Ath12kWifi, DarwinBoot, ArmDTPlatform, AdrenoMetal, GopFramebuffer, UniXNU-sm8550-common) · [AFK-surf/xnulinux](https://github.com/AFK-surf/xnulinux) (XNU/Linux boot and kernel reference) · [mccding/UniXNU-sheng](https://github.com/mccding/UniXNU-sheng) (UniXNU-sheng branch reference) · [torvalds/linux](https://github.com/torvalds/linux) (`drm/msm` / `dma-buf` / `fastrpc` design reference) |
| **GPU & native Metal pipeline** | [gdsjzh/SnapMetal](https://github.com/gdsjzh/SnapMetal) (native zero-translation Metal reference) · [mesa/mesa](https://gitlab.freedesktop.org/mesa/mesa) (freedreno / ir3 / adreno_pm4 design reference) · [Snapintosh/air2ir3](https://github.com/Snapintosh/air2ir3) (AIR → IR3 shader compilation reference) · [Snapintosh/SnapAdreno](https://github.com/Snapintosh/SnapAdreno) (Adreno driver reference) · [ry-diffusion/Crimson](https://github.com/ry-diffusion/Crimson) (GPU / shader pipeline reference) |
| **Device & wireless / ecosystem drivers** | [yzddmr6/onepluspad-2pro-macos](https://github.com/yzddmr6/onepluspad-2pro-macos) (OnePlus Pad 2 Pro · SM8750 / Adreno 830 core reference) · [IssacL04/UniXNU-sm8750-common](https://github.com/IssacL04/UniXNU-sm8750-common) (Sm8750Platform kits) · [yzddmr6/xiaomipad-8pro-mainline](https://github.com/yzddmr6/xiaomipad-8pro-mainline) (mainline Linux kernel reference) · [u0er/Unixnu-WCN7860-WiFiDriver](https://github.com/u0er/Unixnu-WCN7860-WiFiDriver) (WCN7860 Wi-Fi driver reference) · [zheznanohana/nekodrop](https://github.com/zheznanohana/nekodrop) (AirDrop / AWDL protocol reference) · [slwyts/Project-SunUEFI](https://github.com/slwyts/Project-SunUEFI) (SunUEFI boot and partition naming origin) |
| **Tools & community contributions** | [sqlsec/Snapdragon-Hackintosh](https://github.com/sqlsec/Snapdragon-Hackintosh) (Major Contribution) |

And all contributors. Full list: `refs/INDEX.md`.

## License

This project's original code is released under the [MIT License](LICENSE); third-party code is described in [NOTICE](NOTICE). Each source file follows the license in its header.

## Support

If this project helps you, consider buying the author a coffee:

<p align="center">
  <img src="docs/assets/wechat-donate.png" width="200" alt="WeChat Pay"><br>
  WeChat Pay
</p>

### Token Sponsors

Listed in no particular order — thank you to everyone who sponsored development and AI Token compute for this project! (38 sponsors)

<p align="center">
  <code>陀螺</code> · <code>wosdkdhbwjs</code> · <code>Elwis.</code> · <code>Zzzz丶</code> · <code>liuxiaoming</code> · <code>interP</code> · <code>汐シャドー°（wx哪鹕不鹈鹈哪鹕）</code> · <code>兴起</code> · <code>轻舟已过万重山</code> · <code>Pleasure API</code> · <code>小豪</code> · <code>Archy</code> · <code>seiyou</code> · <code>花开、若夕</code> · <code>Sky.Zhu</code> · <code>ctby</code> · <code>MX</code> · <code>知与君同</code> · <code>泽日一番</code> · <code>╰ 靖﹎℡</code> · <code>程先明</code> · <code>薄雾</code> · <code>cheinrhaeguo</code> · <code>bakuman</code> · <code>满冬</code> · <code>Yuan-Hao</code> · <code>大低谷纪念碑</code> · <code>向国庆</code> · <code>Yosemite（aliez）</code> · <code>cotton_pro</code> · <code>かん先森</code> · <code>陈</code> · <code>wandayu3306</code> · <code>雨落人</code> · <code>周先生</code> · <code>大马</code> · <code>Daniel兔兔</code> · <code>Accelerator</code>
</p>
