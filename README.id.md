<div align="center">

# KerneLab Releases

**Pusat Distribusi Publik Resmi KerneLab (Aplikasi Pendamping Kernel Android)**

[![Latest Release](https://img.shields.io/github/v/release/tekocheng/kernelab-releases?style=flat-square&color=d8b4a0&labelColor=17181e)](https://github.com/tekocheng/kernelab-releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%20--%2016%2B%20(16KB%20ELF)-86efac?style=flat-square&labelColor=17181e)](#unduh-dan-verifikasi-sha-256)
[![Kernel](https://img.shields.io/badge/Kernel-5.10%20%7C%205.15%20%7C%206.1%20%7C%206.6%20GKI-a8c7fa?style=flat-square&labelColor=17181e)](#mode-akses)
[![Edisi](https://img.shields.io/badge/Edition-Free%20Core%20%2B%20Pro-9ca3af?style=flat-square&labelColor=17181e)](#fitur-gratis-vs-kernelab-pro)

[English](README.md) | **Bahasa Indonesia**

</div>

---

Repositori publik ini menjadi saluran resmi untuk rilis APK bertanda tangan, berkas verifikasi `SHA256SUMS.txt`, dan catatan perubahan (changelog) **KerneLab** — aplikasi pendamping kernel Android yang ringan untuk flashing partisi A/B, telemetri perangkat keras, dan tuning sistem berbasis **Kotlin (Jetpack Compose Dual UI: Material 3 + Miuix)** serta **Rust (JNI & CLI root 16 KB ELF page-aligned)**.

Kode sumber aplikasi dikelola di repositori privat. Seluruh tautan unduhan publik, pengecekan pembaruan dalam aplikasi, dan direktori Web Hub mengarah secara eksklusif ke `tekocheng/kernelab-releases`.

---

## Unduh dan Verifikasi SHA-256

1. Buka [**Rilis Terbaru (Latest Release)**](https://github.com/tekocheng/kernelab-releases/releases/latest) dan unduh kedua berkas berikut:
   - `KerneLab-vX.Y.Z.apk` (APK rilis bertanda tangan permanen)
   - `SHA256SUMS.txt` (manifest checksum SHA-256)
2. Verifikasi keutuhan berkas APK sebelum memasang (di Termux, Linux, atau macOS):
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```
   Hasil yang diharapkan: `KerneLab-vX.Y.Z.apk: OK`
3. Pasang APK pada **Android 8.0+ (API 26–35+)**.
   - Seluruh rilis resmi memakai kunci tanda tangan permanen yang sama sehingga pembaruan berikutnya dapat langsung ditimpa tanpa uninstall.
   - Jika sebelumnya memakai build debug/unsigned, uninstall build debug satu kali sebelum memasang rilis resmi.
4. Cek pembaruan berikutnya langsung dari dalam aplikasi lewat **Settings -> Check Update** (otomatis memverifikasi `SHA256SUMS.txt` sebelum instalasi).

---

## Mode Akses

Saat pertama kali dibuka, KerneLab menyediakan 3 mode sesuai hak akses perangkat Anda:

| Mode | Persyaratan | Kemampuan yang Tersedia |
| :--- | :--- | :--- |
| **Root** | KernelSU, KernelSU-Next, SukiSU, APatch, atau Magisk | Fitur penuh: Flasher & Backup Partisi A/B (`boot`, `init_boot`, `vendor_boot`, `vendor_kernel_boot`, `recovery`, `dtbo`, `vbmeta`, `vbmeta_system`), Tuner Sysfs CPU/GPU/ZRAM/VM/I/O/TCP, Smart Charge Limit & Bypass (Pro), Wakelocks, Deep Cache Wipe, Mesin Gaming Native (`fas-rs` / `AsoulOpt`), HyperOS Power Suite (Pro), Kontrol Layar SurfaceFlinger (Pro), serta Menu Kontrol Cepat Notifikasi (HUD, Mode Performa, Refresh Rate, Charging Pro). |
| **Shizuku (Tanpa Root)** | Shizuku v13+ (Wireless ADB) | Kontrol sistem tanpa root: App Freezer, Standby Bucket, AppOps, Kunci Refresh Rate (`60/90/120 Hz`), ART Dexopt (`cmd package compile`), Clear All Apps Cache, `logcat` live, Running Services, inspeksi Thermal HAL, Perekam FPS (Pro), Xiaomi MSA Ad Blocker, dan Menu Kontrol Cepat Notifikasi (HUD, Refresh Rate). |
| **Basic (Standar)** | Izin Android standar | Browser Rilis Kernel & Komparasi, Inspektor Boot/VBMeta Image, Telemetri Live & sensor thermal sysfs, Floating HUD, Menu Kontrol Cepat Notifikasi (kontrol HUD & Monitor), Monitor Baterai + Peringatan Target % / Penuh, Riwayat Baterai, serta Benchmark Native Rust CPU/UFS/Throttling. |

---

## Fitur Gratis vs KerneLab Pro

Seluruh fitur inti KerneLab tetap **Gratis Selamanya**:
- Home Telemetry Deck & Profil Performa Cepat
- Browser Rilis Kernel, Inspektor Boot/VBMeta & Flasher/Backup Partisi A/B
- Live Monitor, Inspektor Thermal, Top Processes & Running Services
- Tuner Dasar CPU, GPU, ZRAM, VM, I/O UFS/NVMe & TCP lengkap dengan Bootloop Guard 15 Detik
- Kunci Refresh Rate, KCAL/HBM/DC Dimming, Apps Control, ART Dexopt & Pembersih Cache
- System Logs (`dmesg`, `logcat`, `pstore`), Floating FPS HUD, Monitor Baterai & Peringatan Cas, serta Xiaomi MSA Ad Blocker

**KerneLab Pro** membuka 8 modul lanjutan dengan lisensi kriptografi **Rust Ed25519** yang diverifikasi **100% offline** setelah aktivasi:
1. **Smart Charge Limit & Bypass Charging** (pembatas pengisian perangkat keras + USB Gaming Bypass)
2. **Perekam Sesi FPS & Frame-Time / Jank + Komparasi 2 Sesi + Ekspor JSON/HTML**
3. **Perekam Kurva Pengisian (0–100%) + Komparasi & Profiler Daya Per-Aplikasi**
4. **Otomasi Per-App Lanjutan** (Auto-HUD, Kunci Kecerahan, Kunci Orientasi, DND, Auto-Freeze saat Keluar)
5. **Qualcomm Bus & Cache Tuner (`DDR / L3 / LLCC / DDRQOS`), CPU OPP Voltage Viewer & FEAS Perfmgr**
6. **Kontrol Layar SurfaceFlinger Universal Non-KCAL (`1015` / `1022` / `1035`)**
7. **ZRAM Writeback (`bd_stat`), Disk Swapfile & RAM Compaction Multi-Level**
8. **Inspektor Thread & Afinitas CPU + HyperOS Power Suite (Joyose Cloud Sync, PowerKeeper & System Daemon)**

### Cara Aktivasi KerneLab Pro

1. Buka **Settings -> KerneLab Pro** di dalam aplikasi KerneLab.
2. Salin **Device ID** perangkat Anda.
3. Hubungi Admin (**`617373686f6c65`**) beserta Device ID Anda untuk mendapatkan salah satu dari:
   - License key standar (`KLAB-XXXX-XXXX-XXXX-XXXX`) untuk aktivasi online satu kali, atau
   - Token offline bertanda tangan (`KLAB1.<payload>.<signature>`) yang terikat ke Device ID Anda.
4. Tempel key atau token offline pada **Settings -> KerneLab Pro** lalu ketuk **Activate**.
   - Setelah aktif, token Ed25519 disimpan terenkripsi di Android Keystore dan diverifikasi secara offline di dalam `libkernelab_core.so`.

---

## Perlindungan Keamanan & Reset Pra-Uninstall

- **Bootloop Guard 15 Detik**: Sebelum profil tuner diterapkan saat boot, KerneLab memasang penanda stabilitas. Jika perangkat crash atau reboot ulang dalam 15 detik pertama, **Apply on Boot** otomatis dinonaktifkan pada boot berikutnya agar setelan bawaan kernel tetap aman.
- **Pengaman Flash Partisi**: Setiap berkas `.img` mentah dicek terhadap kapasitas partisi, divalidasi magic header binernya (`ANDROID!`, `VNDRBOOT`, `AVB0`, `DTBO`, `FDT`), ditolak bila keliru memilih arsip/eksekutabel, serta diverifikasi ulang SHA-256 read-back setelah penulisan.
- **Reset Pra-Uninstall**: Sebelum meng-uninstall KerneLab, jalankan **Settings -> Reset All Tweaks (Pre-Uninstall)** untuk mengembalikan seluruh tweak persisten (Joyose, PowerKeeper, System Daemon, MSA/Private DNS, Qualcomm bus/FEAS, SurfaceFlinger, Refresh Rate, Skala Animasi, aturan Per-App, dan mesin gaming) ke kondisi bawaan.

---

## Penafian (Disclaimer) & Batasan Tanggung Jawab

**KerneLab** disediakan **"APA ADANYA" (AS-IS)** tanpa jaminan dalam bentuk apa pun, baik tersurat maupun tersirat.

- Mengubah parameter kernel, frekuensi CPU/GPU, ZRAM, switch pengisian daya, menjalankan daemon gaming root, maupun melakukan flashing partisi boot/sistem dengan **akses Root** mengandung risiko bawaan seperti bootloop, panas berlebih, penurunan umur baterai, ketidakstabilan sistem, atau kehilangan data.
- **Pengguna bertanggung jawab penuh** atas setiap pengaturan, tweak, atau proses flashing yang dijalankan pada perangkatnya. Pengembang dan maintainer **tidak bertanggung jawab atas segala bentuk kerusakan perangkat, brick, bootloop, hangusnya garansi, maupun kehilangan data**.
- Selalu buat dan simpan cadangan terverifikasi partisi `boot` / `init_boot` bawaan di luar perangkat sebelum melakukan flashing kernel atau image kustom.

---

## Tautan Terkait & Atribusi Pihak Ketiga

- **Web KerneLab Hub**: [tekocheng.github.io/kernel-builder](https://tekocheng.github.io/kernel-builder/)
- **Rilis Kernel Builder (`marble`)**: [`tekocheng/kernel-builder`](https://github.com/tekocheng/kernel-builder)

**Atribusi Pustaka Open Source Pihak Ketiga**:
- Jetpack Compose, AndroidX, OkHttp, Haze, Shizuku API, Miuix (Apache-2.0)
- Pustaka Rust `serde`, `serde_json`, `sha2`, `zip`, `jni` (MIT / Apache-2.0)
- Pustaka Rust `ed25519-dalek` (BSD-3-Clause)
