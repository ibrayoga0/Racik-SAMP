<div align="center">

<img src="assets/banner.jpg" alt="Racik-SAMP — All-in-One GTA SA-MP Installer" width="100%" />

<br />
<br />

**All-in-One Installer & Mod Manager untuk GTA San Andreas Multiplayer (SA-MP)**
<br />
<sub>Pemasangan otomatis, urutan kompatibel, backup vanilla aman, cache permanen, dan notifikasi update in-game untuk semua versi SA-MP.</sub>

<br />
<br />

[![Latest Release](https://img.shields.io/github/v/release/ibrayoga0/Racik-SAMP?style=for-the-badge&logo=github&logoColor=white&label=RELEASE&color=23A55B&labelColor=0E1012)](https://github.com/ibrayoga0/Racik-SAMP/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ibrayoga0/Racik-SAMP/total?style=for-the-badge&logo=cloud&logoColor=white&label=DOWNLOADS&color=52DA7E&labelColor=0E1012)](https://github.com/ibrayoga0/Racik-SAMP/releases)
[![Windows](https://img.shields.io/badge/WINDOWS-10%20%2F%2011-0E1012?style=for-the-badge&logo=windows11&logoColor=6CB6FF&color=1B1F23&labelColor=0E1012)](https://github.com/ibrayoga0/Racik-SAMP/releases/latest)
[![SA-MP](https://img.shields.io/badge/SA--MP-0.3.7%20R1--R5%20%7C%200.3.DL-FF9A3C?style=for-the-badge&labelColor=0E1012)](https://github.com/ibrayoga0/Racik-SAMP/releases/tag/pack-v1.0.0)
[![License](https://img.shields.io/github/license/ibrayoga0/Racik-SAMP?style=for-the-badge&color=2A3036&labelColor=0E1012)](LICENSE)

<br />

[![Download Racik-SAMP](https://img.shields.io/badge/⬇%20%20UNDUH%20RACIK--SAMP.EXE-LATEST%20RELEASE-23A55B?style=for-the-badge&labelColor=0E1012)](https://github.com/ibrayoga0/Racik-SAMP/releases/latest)

<br />

[Fitur Utama](#-fitur-utama) •
[Daftar Paket](#-daftar-paket-tersedia) •
[Cara Menggunakan](#-cara-menggunakan) •
[Auto Update](#-notifikasi-update-otomatis) •
[Uninstall Aman](#-keamanan--uninstall-bersih)

</div>

---

## ✨ Fitur Utama

| | Fitur | Deskripsi |
| :---: | :--- | :--- |
| 🎯 | **Instalasi Terurut & Anti-Bentrok** | Seluruh komponen dipasang sesuai urutan kompatibilitas GTA:SA & SA-MP, menghindari bug perubahan versi client maupun konflik ASI Loader. |
| 🧩 | **SAMPFUNCS Auto-Match** | Versi SAMPFUNCS otomatis menyesuaikan versi SA-MP Client yang kamu pilih (`0.3.7-R1`, `R3`, `R5`, atau `0.3.DL`) tanpa perlu ekstrak folder manual. |
| 🛡️ | **Backup Vanilla Otomatis** | Setiap file asli GTA:SA otomatis diamankan sebelum ditimpa sehingga folder game bisa dipulihkan kembali tanpa error. |
| 🧹 | **Safe Layered Uninstall** | Uninstall komponen satuan tidak akan menghapus file bersama milik mod lain, dan file asli GTA:SA langsung dipulihkan dari backup. |
| 💾 | **Cache Download Permanen** | Arsip yang sudah diunduh disimpan secara permanen di cache lokal (terverifikasi SHA-256) agar bisa dipasang ke folder GTA:SA lain tanpa unduh ulang. |
| 🔔 | **In-Game Update Notifier** | Plugin ASI ringan yang mendukung semua versi SA-MP (`R1`–`R5` & `0.3.DL`) — diam total saat offline/terbaru, muncul rapi di chat saat ada pembaruan. |
| ⚡ | **Single-File Portable** | Cukup unduh satu file `Racik-SAMP.exe` tanpa perlu install .NET Runtime tambahan. |

---

## 📦 Daftar Paket Tersedia

Semua arsip juga tersedia untuk unduh manual melalui halaman **[Mod Pack Releases](https://github.com/ibrayoga0/Racik-SAMP/releases/tag/pack-v1.0.0)**.

| Kategori | Komponen | Pilihan Versi | Lokasi Target |
| :--- | :--- | :--- | :--- |
| **Core** | GTA SA 1.0 US EXE | `1.0 US (HOODLUM/Compact)` | Root GTA:SA |
| **CLEO** | CLEO Library | `v4.4.0` – `v4.4.4`, `v5.0.0` – `v5.5.1` | Root GTA:SA |
| **ModLoader** | ModLoader | `v0.2.1` – `v0.2.5`, `v0.3.4` – `v0.3.10` | Root GTA:SA |
| **SAMP Addon** | SAMP Addon *(Opsional)* | `2.4`, `2.5`, `2.6`, `2.7`, `2.8` | Root GTA:SA |
| **SAMP Client** | SA-MP Client | `0.3.7-R1`, `R2`, `R3`, `R4`, `R5`, `0.3.DL` | Root GTA:SA + Registry |
| **SAMPFUNCS** | SAMPFUNCS | `5.4.1`, `5.7.1` *(R1 / R3 / R5 / 0.3.DL)* | Root GTA:SA |
| **MoonLoader** | MoonLoader | `v0.24`, `v0.26`, `v0.27p3` | Root GTA:SA |
| **ASI Loader** | Silent's ASI Loader | `v1.3` | Root GTA:SA |
| **Mod ASI** | RacikSAMP Update Notifier | `v1.0.1` *(All SA-MP Version)* | `/scripts` |
| **Fixes** | High Polling Rate Fix, Text Cache Fix | `v1.0.0` | `/scripts` |

> [!NOTE]
> Kategori mod tambahan seperti **Mod ASI** (`/scripts`), **Script CLEO** (`.cs`), **Plugin SF** (`.sf`), **Script Lua** (`.lua`), dan **Fixes** akan otomatis muncul di aplikasi setiap kali katalog diperbarui.

---

## 🚀 Cara Menggunakan

1. Pastikan kamu sudah memiliki instalasi **GTA San Andreas** di PC.
2. Unduh **`Racik-SAMP.exe`** dari halaman **[Latest Release](https://github.com/ibrayoga0/Racik-SAMP/releases/latest)**.
3. Jalankan **`Racik-SAMP.exe`**, lalu klik **Pilih folder** dan arahkan ke root folder GTA:SA (tempat `gta_sa.exe` berada).
4. Pilih komponen dan versi yang diinginkan *(pilihan default yang direkomendasikan sudah otomatis tercentang untuk instalasi pertama)*.
5. Klik **Pasang Komponen** dan tunggu hingga proses unduh & ekstraksi selesai.

> [!TIP]
> Setelah pemasangan selesai, `Racik-SAMP.exe` otomatis tersalin ke `<FolderGTA>\RacikSAMP\`. Kamu cukup membukanya kembali dari folder tersebut kapan saja untuk menambah mod, memperbarui versi, atau meng-uninstall komponen.

---

## 🔔 Notifikasi Update Otomatis

- **Di dalam Game (In-Game)**:
  - `RacikSampUpdate.asi` mengecek pembaruan katalog secara otomatis di background tanpa menyebabkan lag atau freeze.
  - Jika sudah versi terbaru atau sedang offline, **tidak ada pesan apa pun** yang muncul.
  - Jika ada pembaruan mod atau katalog baru, informasi ringkas akan tampil di chat SA-MP.
- **Di Aplikasi Racik-SAMP**:
  - Buka `Racik-SAMP.exe` → kartu notifikasi **Update tersedia** otomatis muncul di sidebar kiri.
  - Klik **Lihat pembaruan** → **Pilih semua pembaruan** → **Pasang**. File versi lama otomatis dibersihkan dan digantikan versi terbaru.

---

## 🛡️ Keamanan & Uninstall Bersih

- **Uninstall Komponen Satuan**: Buka tab **Terpasang** (atau klik ikon tempat sampah pada komponen) → file bersama yang masih dipakai komponen lain tetap terjaga, dan file vanilla GTA:SA dipulihkan otomatis.
- **Pasang Ulang (Repair)**: Klik ikon refresh pada komponen terpasang untuk mengekstrak ulang langsung dari cache jika ada file yang tidak sengaja terhapus atau rusak.
- **Uninstall Penuh Racik-SAMP**: Menghapus seluruh mod terpasang, memulihkan semua file asli GTA:SA dari backup, dan menghapus folder `RacikSAMP` — sementara cache unduhan permanen tetap tersimpan di `%LocalAppData%\RacikSAMP\cache\` (bisa dihapus manual lewat tab **Cache & Log**).

---

<div align="center">

Dibuat dan dikelola oleh **Ibraheem** ([@ibrayoga0](https://github.com/ibrayoga0))
<br />
<sub>Jika menemukan kendala atau ingin request penambahan mod ke katalog, silakan buka <a href="https://github.com/ibrayoga0/Racik-SAMP/issues">GitHub Issues</a>.</sub>

</div>
