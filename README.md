# Investigasi Forensik Digital, Respons Insiden (DFIR) & Reverse Engineering — Malware RedBoot

Dokumentasi investigasi forensik digital, respons insiden (DFIR), dan analisis *reverse engineering* statis pada kasus **RedBoot** (`PC_Korban`, case `Investigasi_RedBoot`) menggunakan **Guymager 0.8.13**, **Autopsy Forensic Browser 2.24**, dan **Ghidra 11.0.3** di lingkungan Kali Linux.

---

## 1. Ringkasan Investigasi, DFIR & Reverse Engineering

Investigasi ini mencakup akuisisi citra disk berformat EnCase 6 (`.Exx`), verifikasi integritas bukti digital, analisis tabel partisi dan volume sistem berkas secara *read-only*, pemetaan artefak serangan pada *host* korban, serta analisis *reverse engineering* statis biner `RedBoot.exe`.

Pada sistem korban teridentifikasi berkas pengguna dan *shortcut* yang terdampak ekstensi `.locked` pada partisi NTFS `D:/` (termasuk direktori `D:/Users/Cybersecurity/Documents/`). Pada analisis *reverse engineering* di Ghidra 11.0.3, `RedBoot.exe` (`2,678,784 bytes`, `x86:LE:32:default`) teridentifikasi sebagai Portable Executable (PE) 32-bit yang terbungkus *packer* **UPX** dengan rutin *unpacker* di `entry` (`005b2ae0`) yang menjalankan penyalinan dan dekompresi memori, perubahan proteksi memori via `VirtualProtect`, serta pemuatan pustaka dinamis via `LoadLibraryA`.

## 2. Akuisisi Disk EnCase 6 & Verifikasi Integritas (Guymager)

- **Perangkat & Konfigurasi:** Mendokumentasikan perangkat `/dev/sda` (`ST250DM000-1BD141`, serial `9VYG3Y97`, `250.059.350.016 bytes` / 233GiB / 250GB, *sector size* 512) dan `/dev/sdb` (`WDC_WD10JPLX-00MBPT0`, serial `JR1000BNJVHUHE`, 1,0TB), format *Expert Witness Format* (`.Exx`, *split size* 2047 MiB), *case number* `RedBoot`, *examiner* `Abdul`, serta catatan `6VCV1ZLF` (tujuan `/media/sda1/datakorban/` dengan nama `Tuasikal` untuk `/dev/sdb`, dan `/media/ventoy_rw/datakorban/` dengan nama `Abdul.Exx` / `Abdul.info` untuk `/dev/sda`).
- **Integritas & Verifikasi:** Kalkulasi MD5 dan SHA-256 serta *image verification* diaktifkan pada Guymager; proses akuisisi dan verifikasi citra `/dev/sda` selesai dengan status `Finished - Verified & ok (100%)`.
- **Bukti Screenshot:**
  - [Screenshot_2026-12-07_13_05_20.jpg](screenshots/guymager/Screenshot_2026-12-07_13_05_20.jpg)
  - [Screenshot_2026-12-07_13_05_21.jpg](screenshots/guymager/Screenshot_2026-12-07_13_05_21.jpg)
  - [Screenshot_2026-12-07_13_05_22.jpg](screenshots/guymager/Screenshot_2026-12-07_13_05_22.jpg)
  - [Screenshot_2026-12-07_13_05_23.jpg](screenshots/guymager/Screenshot_2026-12-07_13_05_23.jpg)

## 3. Analisis Partisi Read-Only & Pemetaan Artefak (Autopsy)

- **Inisialisasi Case & Host:** Menjalankan Autopsy Forensic Browser 2.24 (`http://localhost:9999/autopsy`) di Kali Linux dengan case `Investigasi_RedBoot` (Investigator: `Tuasikal_Abdul`) dan host `PC_Korban` (`/var/lib/autopsy/Investigasi_RedBoot/PC_Korban/`).
- **Penambahan Image & Struktur Partisi:** Menautkan citra dari `/mnt/ewf_tuasikal/ewf1` sebagai *Disk (Symlink)*, membaca tabel partisi (`mmls`, sektor 512-byte), dan memetakan volume NTFS `C:/` (`2048–104447`), NTFS `D:/` (`104448–132049380`), `E:/` (`132050944–133119999`), serta `F:/` (`133122048–488394751`) secara *read-only*.
- **Pemetaan Artefak `.locked`:**
  - Pada `D:/Users/Cybersecurity/Documents/` tercatat berkas `.locked` dengan *timestamp* sekitar `2026-12-10 23:14:25 (WIB)` dan `23:22:25 (WIB)`, meliputi `ABDUL_RAHMAN_TUASIKAL_CV.pdf.locked` (`159312 bytes`, Meta `115194-128-4`), `Bug Report YesWeHack.pdf.locked` (`1784096 bytes`, Meta `115169-128-4`), `CV_ABDUL_RAHMAN_TUASIKAL.pdf.locked` (`179776 bytes`, Meta `115167-128-4`), dan `desktop.ini.locked` (`416 bytes`, Meta `115168-128-1`).
  - Pada penelusuran berkas lain di `D:/` juga ditemukan *shortcut* berakhiran `.locked` seperti `Hard Disk Low Level Format Tool.lnk.locked`, `Microsoft Edge.lnk.locked`, `ventoy-1.1.18-windows - Shortcut.lnk.locked`, serta `desktop.ini.locked`.
- **Bukti Screenshot:**
  - [Screenshot_2026-12-07_13_05_19.png](screenshots/artifacts-locked/Screenshot_2026-12-07_13_05_19.png)
  - [Screenshot_2026-12-07_13_05_24.png](screenshots/autopsy/Screenshot_2026-12-07_13_05_24.png)
  - [Screenshot_2026-12-07_13_05_25.png](screenshots/autopsy/Screenshot_2026-12-07_13_05_25.png)
  - [Screenshot_2026-12-07_13_05_26.png](screenshots/autopsy/Screenshot_2026-12-07_13_05_26.png)
  - [Screenshot_2026-12-07_13_05_27.png](screenshots/autopsy/Screenshot_2026-12-07_13_05_27.png)
  - [Screenshot_2026-12-07_13_05_29.png](screenshots/autopsy/Screenshot_2026-12-07_13_05_29.png)
  - [Screenshot_2026-12-07_13_05_30.png](screenshots/autopsy/Screenshot_2026-12-07_13_05_30.png)
  - [Screenshot_2026-12-07_13_05_31.png](screenshots/autopsy/Screenshot_2026-12-07_13_05_31.png)
  - [Screenshot_2026-12-07_13_05_32.png](screenshots/autopsy/Screenshot_2026-12-07_13_05_32.png)
  - [Screenshot_2026-12-07_13_05_33.png](screenshots/autopsy/Screenshot_2026-12-07_13_05_33.png)
  - [Screenshot_2026-12-07_13_05_34.png](screenshots/autopsy/Screenshot_2026-12-07_13_05_34.png)
  - [Screenshot_2026-12-07_13_05_35.png](screenshots/autopsy/Screenshot_2026-12-07_13_05_35.png)
  - [Screenshot_2026-12-07_13_05_36.png](screenshots/autopsy/Screenshot_2026-12-07_13_05_36.png)
  - [Screenshot_2026-12-07_13_05_37.png](screenshots/autopsy/Screenshot_2026-12-07_13_05_37.png)
  - [Screenshot_2026-12-07_13_05_38.png](screenshots/autopsy/Screenshot_2026-12-07_13_05_38.png)

## 4. Reverse Engineering Statis Biner RedBoot.exe (Ghidra 11.0.3)

- **Metadata & Berkas Terkait:**
  - **Sampel:** `/home/kali/Downloads/RedBoot.exe` (`2,678,784 bytes`, 6 Memory Blocks pada `00400000–0068dfff`, `x86:LE:32:default (3.0)`, Little Endian, Relocatable `true`, SectionAlignment `4096`, Compiler `visualstudio:unknown`, FileVersion `1.0.0.0`, ProductVersion `3.3.14.2`)
  - **MD5:** `e0340f456f76993fc047bc715dfdae6a`
  - **SHA-256:** `1001a8c7f33185217e6e1bdbb8dba9780d475da944684fb4bf1fc04809525887`
  - **Berkas Ekstraksi:** Penyalinan `main.exe` (`1.2M`) dan `main_unpacked.exe` (`1.7M`) ke `~/Downloads/`.
- **Seksi & DOS Header:** Memuat `Headers`, seksi `UPX0`, `UPX1`, `.rsrc`, serta blok `tdb` (dengan peringatan *conflicting data* sekitar `0068d2be` dst. saat pemuatan); pada `IMAGE_DOS_HEADER_00400000` (`00400000–00400fff`) terdapat magic `MZ` (`4d 5a`), `e_lfanew` `110h` (`0x110`), dan `XREF[4]` dari `00400144` serta rutin `entry` (`005b2c86`, `005b2c96`, `005b2cab`).
- **Stub Unpacker UPX (`entry` di `005b2ae0–005b2cb4`):** Menyimpan register via `PUSHAD`, menyalin data dari `DAT_0055d000` (`UPX1`) ke `DAT_00401000` (`UPX0`) pada `LAB_005b2af0`, menjalankan *loop* dekompresi dan penyesuaian *offset* (`005b2c75–005b2c80`), mengubah proteksi memori lewat `KERNEL32.DLL::VirtualProtect` (`005b2c97` dan `005b2cac`, flag `0x4`), memuat pustaka dinamis via `LoadLibraryA`, lalu memulihkan register melalui `POPAD` (`005b2caf`).
- **Bukti Screenshot:**
  - [Screenshot_2026-12-07_13_05_39.png](screenshots/ghidra-and-files/Screenshot_2026-12-07_13_05_39.png)
  - [Screenshot_2026-12-07_13_05_40.png](screenshots/ghidra-and-files/Screenshot_2026-12-07_13_05_40.png)
  - [Screenshot_2026-12-11_12-16-48.png](screenshots/ghidra-and-files/Screenshot_2026-12-11_12-16-48.png)
  - [Screenshot_2026-12-11_12-17-41.png](screenshots/ghidra-and-files/Screenshot_2026-12-11_12-17-41.png)
  - [Screenshot_2026-12-11_12-18-39.png](screenshots/ghidra-and-files/Screenshot_2026-12-11_12-18-39.png)
  - [Screenshot_2026-12-11_12-21-43.png](screenshots/ghidra-and-files/Screenshot_2026-12-11_12-21-43.png)
  - [Screenshot_2026-12-11_12-24-42.png](screenshots/ghidra-and-files/Screenshot_2026-12-11_12-24-42.png)
  - [Screenshot_2026-12-11_12-27-03.png](screenshots/ghidra-and-files/Screenshot_2026-12-11_12-27-03.png)

## 5. Struktur Direktori Repositori

```text
├── README.md
└── screenshots/
    ├── artifacts-locked/
    │   └── Screenshot_2026-12-07_13_05_19.png
    ├── guymager/
    │   ├── Screenshot_2026-12-07_13_05_20.jpg
    │   ├── Screenshot_2026-12-07_13_05_21.jpg
    │   ├── Screenshot_2026-12-07_13_05_22.jpg
    │   └── Screenshot_2026-12-07_13_05_23.jpg
    ├── autopsy/
    │   ├── Screenshot_2026-12-07_13_05_24.png
    │   ├── Screenshot_2026-12-07_13_05_25.png
    │   ├── Screenshot_2026-12-07_13_05_26.png
    │   ├── Screenshot_2026-12-07_13_05_27.png
    │   ├── Screenshot_2026-12-07_13_05_29.png
    │   ├── Screenshot_2026-12-07_13_05_30.png
    │   ├── Screenshot_2026-12-07_13_05_31.png
    │   ├── Screenshot_2026-12-07_13_05_32.png
    │   ├── Screenshot_2026-12-07_13_05_33.png
    │   ├── Screenshot_2026-12-07_13_05_34.png
    │   ├── Screenshot_2026-12-07_13_05_35.png
    │   ├── Screenshot_2026-12-07_13_05_36.png
    │   ├── Screenshot_2026-12-07_13_05_37.png
    │   └── Screenshot_2026-12-07_13_05_38.png
    └── ghidra-and-files/
        ├── Screenshot_2026-12-07_13_05_39.png
        ├── Screenshot_2026-12-07_13_05_40.png
        ├── Screenshot_2026-12-11_12-16-48.png
        ├── Screenshot_2026-12-11_12-17-41.png
        ├── Screenshot_2026-12-11_12-18-39.png
        ├── Screenshot_2026-12-11_12-21-43.png
        ├── Screenshot_2026-12-11_12-24-42.png
        └── Screenshot_2026-12-11_12-27-03.png
```
