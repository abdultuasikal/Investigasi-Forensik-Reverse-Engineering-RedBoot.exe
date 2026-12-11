# Investigasi Forensik Digital & Respons Insiden (DFIR) — Kasus RedBoot

Dokumentasi investigasi forensik digital, respons insiden (DFIR), dan analisis reverse engineering statis pada kasus RedBoot (PC_Korban, case Investigasi_RedBoot) menggunakan Guymager 0.8.13, Autopsy Forensic Browser 2.24, dan Ghidra 11.0.3 di lingkungan Kali Linux.

## 1. Ringkasan Investigasi & Respons Insiden

Investigasi ini mencakup akuisisi citra disk berformat EnCase 6 (.Exx), verifikasi integritas bukti digital, analisis tabel partisi dan volume sistem berkas secara read-only, pemetaan artefak serangan pada host korban, serta bedah struktur dan rutin unpacker biner RedBoot.exe.

Pada sistem korban teridentifikasi berkas pengguna dan shortcut yang terdampak ekstensi .locked pada partisi NTFS D:/ (termasuk direktori D:/Users/Cybersecurity/Documents/). Pada sisi biner, RedBoot.exe (2,678,784 bytes, x86:LE:32:default) teridentifikasi sebagai Portable Executable (PE) 32-bit yang terbungkus packer UPX dengan rutin unpacker di entry (005b2ae0) yang menjalankan penyalinan dan dekompresi memori, perubahan proteksi memori via VirtualProtect, serta pemuatan pustaka dinamis via LoadLibraryA.

## 2. Akuisisi Disk EnCase 6 & Verifikasi Integritas (Guymager)

- **Perangkat & Konfigurasi:** Mendokumentasikan perangkat /dev/sda (ST250DM000-1BD141, serial 9VYG3Y97, 250.059.350.016 bytes / 233GiB / 250GB, sector size 512) dan /dev/sdb (WDC_WD10JPLX-00MBPT0, serial JR1000BNJVHUHE, 1,0TB), format Expert Witness Format (.Exx, split size 2047 MiB), case number RedBoot, examiner Abdul, serta catatan 6VCV1ZLF (tujuan /media/sda1/datakorban/ dengan nama Tuasikal untuk /dev/sdb, dan /media/ventoy_rw/datakorban/ dengan nama Abdul.Exx / Abdul.info untuk /dev/sda).
- **Integritas & Verifikasi:** Kalkulasi MD5 dan SHA-256 serta image verification diaktifkan pada Guymager; proses akuisisi dan verifikasi citra /dev/sda selesai dengan status Finished - Verified & ok (100%).
- **Bukti Screenshot:**
  - screenshots/guymager/Screenshot_2026-12-07_13_05_20.jpg
  - screenshots/guymager/Screenshot_2026-12-07_13_05_21.jpg
  - screenshots/guymager/Screenshot_2026-12-07_13_05_22.jpg
  - screenshots/guymager/Screenshot_2026-12-07_13_05_23.jpg

## 3. Analisis Partisi Read-Only & Pemetaan Artefak (Autopsy)

- **Inisialisasi Case & Host:** Menjalankan Autopsy Forensic Browser 2.24 (http://localhost:9999/autopsy) di Kali Linux dengan case Investigasi_RedBoot (Investigator: Tuasikal_Abdul) dan host PC_Korban (/var/lib/autopsy/Investigasi_RedBoot/PC_Korban/).
- **Penambahan Image & Struktur Partisi:** Menautkan citra dari /mnt/ewf_tuasikal/ewf1 sebagai Disk (Symlink), membaca tabel partisi (mmls, sektor 512-byte), dan memetakan volume NTFS C:/ (2048–104447), NTFS D:/ (104448–132049380), E:/ (132050944–133119999), serta F:/ (133122048–488394751) secara read-only.
- **Pemetaan Artefak .locked:**
  - Pada D:/Users/Cybersecurity/Documents/ tercatat berkas .locked dengan timestamp sekitar 2026-12-10 23:14:25 (WIB) dan 23:22:25 (WIB), meliputi ABDUL_RAHMAN_TUASIKAL_CV.pdf.locked
