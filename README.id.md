<div align="center">

<img src="appicon-256.png" width="96" height="96" alt="Ikon D7-ZIP Classical" />

# D7-ZIP Classical

**Manajer arsip native macOS & browser file dua panel klasik yang dibangun langsung di atas inti C++ resmi 7-Zip (`26.06`) karya Igor Pavlov.**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [粵語（廣東話）](README.yue.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md) · [العربية](README.ar.md)<br />
[বাংলা](README.bn.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [اردو](README.ur.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md)

![Platform](https://img.shields.io/badge/macOS-14.0%2B-blue)
![Architecture](https://img.shields.io/badge/Arsitektur-Universal%20(Apple%20Silicon%20%2B%20Intel)-black)
![7-Zip Core](https://img.shields.io/badge/7--Zip%20Core-26.06-brightgreen)
![Languages](https://img.shields.io/badge/Bahasa-95-orange)

</div>

---

## Ringkasan

**D7-ZIP Classical** menghadirkan kecepatan dan tata letak klasik dua panel dari **7-Zip File Manager** Windows ke macOS sebagai aplikasi SwiftUI + AppKit native yang didukung langsung oleh mesin C++ resmi **7-Zip 26.06**.

## Mengapa D7-ZIP Classical? (100% Kompatibel dengan Ekstraktor Bawaan Windows)

> [!TIP]
> **Mengatasi Masalah File ZIP macOS yang Gagal Diekstrak di Windows Explorer**
> Banyak pengguna melaporkan bahwa file `.zip` yang dibuat dengan Archive Utility bawaan macOS sering gagal saat diekstrak dengan fitur bawaan "Extract All" di Windows 10/11, menghasilkan nama file rusak/acak, atau memenuhi folder dengan file sampah `__MACOSX` dan `._*`.
>
> **D7-ZIP Classical dioptimalkan dan diuji khusus untuk kompatibilitas Windows penuh:**
> - Mengemas `.zip` dengan mesin resmi **7-Zip 26.06** menggunakan flag **UTF-8 ketat (`-mcu=on`, PKZIP Bit 11)** dan **Deflate** standar.
> - Secara otomatis mengecualikan metadata **`__MACOSX`**, **`.DS_Store`**, dan **`._*`** secara default.
> - Mendukung enkripsi **ZipCrypto (Kompatibel Windows)** selain AES-256 — teruji dapat dibuka bersih oleh ekstraktor ZIP bawaan Windows tanpa error.

## Tangkapan Layar

<table>
  <tr>
    <td width="58%" align="center">
      <img src="file-manager.png" alt="Manajer File Dua Panel" /><br />
      <sub><b>Mode Klasik 2-Panel (F9)</b></sub>
    </td>
    <td width="42%" align="center">
      <img src="add-to-archive.png" alt="Dialog Tambah ke Arsip" /><br />
      <sub><b>Opsi Kompresi</b></sub>
    </td>
  </tr>
</table>

## Fitur Utama

- **Inti Resmi 7-Zip 26.06 Universal (`arm64` + `x86_64`)** tanpa dependensi CLI eksternal.
- **UI Klasik 7-Zip File Manager**: Mode 1 atau **2 panel (`F9`)**, pintasan `F2`–`F7`, Quick Look (`F3`), Properti (`Cmd+I`), dan uji integritas arsip (**Test Archive**).
- **Ekstensi Klik Kanan Finder & Layanan macOS**: Jalankan **Open Archive**, **Extract Here**, **Extract Files...**, **Add to Archive...**, **Test Archive**, **Konversi RAR ke 7z/ZIP**, dan **Checksum CRC/SHA** dalam jendela ringkas terpisah tanpa membuka jendela utama.
- **Dukungan Format Lengkap**: Buat `7z`, `zip`, `tar`, `gzip`, `bzip2`, `xz`; buka & ekstrak `7z`, `zip`, `rar` / `rar5`, `tar`, `gz`, `bz2`, `xz`, `tgz`, `cab`, `iso`, volume `.001`, dll.
- **Utilitas Bawaan**: Benchmark CPU, Split/Combine File, Kalkulator Checksum, Asosiasi File, dan **Pemeriksaan Pembaruan Opsional** via GitHub Releases (dapat dimatikan di Pengaturan).
- **95 Bahasa Antarmuka** yang diadaptasi dari paket bahasa resmi 7-Zip.

## Persyaratan & Instalasi

- **macOS 14.0 (Sonoma)** atau lebih baru (`Apple Silicon` / `Intel`).
- Unduh `D7-ZIP-Classical.dmg` dari [GitHub Releases](https://github.com/vicrtang/D7-ZIP-Classical/releases) lalu seret **D7Z.app** ke folder **Applications**.
- Pada peluncuran pertama (build sebelum Notarization Apple): klik **Open Anyway** di **System Settings → Privacy & Security**, atau jalankan `xattr -cr /Applications/D7Z.app` di Terminal, lalu aktifkan **D7ZFinderExtension** di **Extensions**.

## Lisensi

- **Inti 7-Zip**: Hak Cipta © 1999–2026 Igor Pavlov ([github.com/ip7z/7zip](https://github.com/ip7z/7zip)) di bawah lisensi **GNU LGPL v2.1+** (dengan pembatasan unRAR pada `Rar*` serta lisensi BSD pada modul LZFSE/ZSTD/XXH64). Lihat [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt) dan [7-Zip License](https://www.7-zip.org/license.txt).
