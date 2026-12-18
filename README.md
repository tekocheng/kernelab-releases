<div align="center">

# KerneLab Releases

**Official Public Distribution Hub for KerneLab (Android Kernel Companion)**

[![Latest Release](https://img.shields.io/github/v/release/tekocheng/kernelab-releases?style=flat-square&color=d8b4a0&labelColor=17181e)](https://github.com/tekocheng/kernelab-releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%20--%2016%2B%20(16KB%20ELF)-86efac?style=flat-square&labelColor=17181e)](#download-and-sha-256-verification)
[![Kernel](https://img.shields.io/badge/Kernel-5.10%20%7C%205.15%20%7C%206.1%20%7C%206.6%20GKI-a8c7fa?style=flat-square&labelColor=17181e)](#access-modes)
[![Edition](https://img.shields.io/badge/Edition-Free%20Core%20%2B%20Pro-9ca3af?style=flat-square&labelColor=17181e)](#free-core-vs-kernelab-pro)

**English** | [Bahasa Indonesia](README.id.md)

</div>

---

This public repository distributes official signed APK releases, cryptographic `SHA256SUMS.txt` manifests, and release changelogs for **KerneLab** — a lightweight Android kernel companion, A/B partition flasher, hardware telemetry monitor, and system tuner built with **Kotlin (Jetpack Compose Dual UI: Material 3 + Miuix)** and **Rust (16 KB ELF page-aligned JNI & root CLI)**.

The application source code is maintained in a private repository. All public downloads, in-app update checks, and Web Hub links resolve exclusively from `tekocheng/kernelab-releases`.

---

## Download and SHA-256 Verification

1. Open [**Latest Release**](https://github.com/tekocheng/kernelab-releases/releases/latest) and download both:
   - `KerneLab-vX.Y.Z.apk` (permanently signed release APK)
   - `SHA256SUMS.txt` (SHA-256 checksum manifest)
2. Verify the APK integrity before installing (in Termux, Linux, or macOS):
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```
   Expected output: `KerneLab-vX.Y.Z.apk: OK`
3. Install the APK on **Android 8.0+ (API 26–35+)**.
   - Official releases share a single persistent release signing key so future updates install smoothly in-place.
   - If migrating from an older unsigned/debug APK, uninstall the debug build once before installing the official signed release.
4. Check future updates inside the app via **Settings -> Check Update** (verifies `SHA256SUMS.txt` automatically before installing).

---

## Access Modes

On first launch, KerneLab lets you pick the privilege mode that matches your device:

| Mode | Requirements | Available Capabilities |
| :--- | :--- | :--- |
| **Root** | KernelSU, KernelSU-Next, SukiSU, APatch, or Magisk | Full suite: A/B Partition Flasher & Backup (`boot`, `init_boot`, `vendor_boot`, `vendor_kernel_boot`, `recovery`, `dtbo`, `vbmeta`, `vbmeta_system`), Sysfs CPU/GPU/ZRAM/VM/I/O/TCP Tuner, Smart Charge Limit & Bypass (Pro), Wakelocks, Deep Cache Wipe, Native Gaming Engines (`fas-rs` / `AsoulOpt`), HyperOS Power Suite (Pro), SurfaceFlinger Display Controls (Pro), and Notification Quick-Control Menu (HUD, Performance Modes, Refresh Rate, Pro Charging). |
| **Shizuku (Rootless)** | Shizuku v13+ (Wireless ADB) | No-root power tools: App Freezer, App Standby Buckets, AppOps, Refresh Rate Lock (`60/90/120 Hz`), ART Dexopt (`cmd package compile`), Clear All Apps Cache, Live `logcat`, Running Services, Thermal HAL inspection, FPS Recorder (Pro), Xiaomi MSA Ad Blocker, and Notification Quick-Control Menu (HUD, Refresh Rate). |
| **Basic (Standard)** | Standard Android permissions | Kernel Releases Browser & Compare, Boot/VBMeta Image Inspector, Live Telemetry & Thermal sysfs readouts, Floating HUD, Notification Quick-Control Menu (HUD & Monitor controls), Battery Monitor + Target % / Full Charge Alerts, Charging History, and Rust Native CPU/UFS/Throttling Benchmarks. |

---

## Free Core vs KerneLab Pro

All core KerneLab capabilities remain **Free Forever**:
- Home Telemetry Deck & Quick Performance Profiles
- Kernel Releases Browser, Boot/VBMeta Inspector & Slot-Aware A/B Partition Flasher / Backup
- Live Monitor, Thermal Inspector, Top Processes & Running Services
- Core CPU, GPU, ZRAM, VM, UFS/NVMe I/O & TCP Tuner with 15-Second Bootloop Guard
- Refresh Rate Lock, KCAL/HBM/DC Dimming, Apps Control, ART Dexopt & Cache Cleaner
- System Logs (`dmesg`, `logcat`, `pstore`), Floating FPS HUD, Battery Monitor & Alerts, and Xiaomi MSA Ad Blocker

**KerneLab Pro** unlocks 8 advanced modules backed by an offline-verifiable **Rust Ed25519** cryptographic license (zero network requirement after activation):
1. **Smart Charge Limit & Bypass Charging** (hardware charge limiter + USB Gaming Bypass)
2. **FPS & Frame-Time / Jank Session Recorder + 2-Session Compare + JSON/HTML Export**
3. **Charging Curve Recorder (0–100%) + Compare & Per-App Power Profiler**
4. **Extended Per-App Automation** (Auto-HUD, Brightness Lock, Orientation Lock, DND, Auto-Freeze on Exit)
5. **Qualcomm Bus & Cache Tuner (`DDR / L3 / LLCC / DDRQOS`), CPU OPP Voltage Viewer & FEAS Perfmgr**
6. **Universal Non-KCAL SurfaceFlinger Display Controls (`1015` / `1022` / `1035`)**
7. **ZRAM Writeback (`bd_stat`), Disk Swapfile & Multi-Level RAM Compaction**
8. **Process Thread & CPU Affinity Inspector + HyperOS Power Suite (Joyose Cloud Sync, PowerKeeper & System Daemon)**

### How to Activate KerneLab Pro

1. Open **Settings -> KerneLab Pro** inside KerneLab.
2. Copy your **Device ID**.
3. Contact Admin (**`617373686f6c65`**) with your Device ID to receive either:
   - A standard license key (`KLAB-XXXX-XXXX-XXXX-XXXX`) for online one-time activation, or
   - A pre-signed offline token (`KLAB1.<payload>.<signature>`) bound to your Device ID.
4. Paste the key or offline token into **Settings -> KerneLab Pro** and tap **Activate**.
   - Once activated, the Ed25519 signature is stored encrypted in Android Keystore and verified offline inside `libkernelab_core.so`.

---

## Safety Protections & Pre-Uninstall Reset

- **15-Second Bootloop Guard**: Before saved tuner profiles apply on boot, KerneLab arms a persistent stability guard. If the device crashes or reboots inside the 15-second window, **Apply on Boot** is automatically disabled on the next boot so stock defaults remain intact.
- **Partition Flash Hard Guards**: Raw `.img` files are checked against partition size, validated for expected binary magic headers (`ANDROID!`, `VNDRBOOT`, `AVB0`, `DTBO`, `FDT`), blocked if an archive/executable is passed by mistake, and verified via read-back SHA-256 after flashing.
- **Pre-Uninstall Reset**: Before uninstalling KerneLab, open **Settings -> Reset All Tweaks (Pre-Uninstall)** to cleanly restore persistent tweaks (Joyose, PowerKeeper, System Daemon, MSA/Private DNS, Qualcomm bus/FEAS, SurfaceFlinger, Refresh Rate, Animation Scale, Per-App rules, and standalone gaming engines) back to stock defaults.

---

## Disclaimer & Liability Notice

**KerneLab** is provided **"AS-IS"** without warranty of any kind, express or implied.

- Modifying kernel parameters, CPU/GPU clocks, ZRAM, charging control nodes, root gaming daemons, or flashing boot/system partitions with **Root access** carries inherent risks, including bootloops, overheating, accelerated battery wear, system instability, or data loss.
- **You are solely responsible** for every setting, tweak, or flash operation executed on your device. The developer and maintainers assume **zero responsibility or liability** for any hardware damage, bricked device, bootloop, voided warranty, or data loss.
- Always create and keep an off-device verified backup of your stock `boot` / `init_boot` partition before flashing custom kernels or images.

---

## Related Links & Third-Party Attributions

- **Web KerneLab Hub**: [tekocheng.github.io/kernel-builder](https://tekocheng.github.io/kernel-builder/)
- **Kernel Builder Releases (`marble`)**: [`tekocheng/kernel-builder`](https://github.com/tekocheng/kernel-builder)

**Third-Party Open Source Attributions**:
- Jetpack Compose, AndroidX, OkHttp, Haze, Shizuku API, Miuix (Apache-2.0)
- Rust crates `serde`, `serde_json`, `sha2`, `zip`, `jni` (MIT / Apache-2.0)
- Rust crate `ed25519-dalek` (BSD-3-Clause)
