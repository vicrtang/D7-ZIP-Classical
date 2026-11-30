<div align="center">

<img src="appicon-256.png" width="96" height="96" alt="D7-ZIP Classical Icon" />

# D7-ZIP Classical

**A native macOS archive manager & classical dual-panel file browser built directly on Igor Pavlov's official 7-Zip C++ core (`26.06`).**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [粵語（廣東話）](README.yue.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md) · [العربية](README.ar.md)<br />
[বাংলা](README.bn.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [اردو](README.ur.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md)

![Platform](https://img.shields.io/badge/macOS-14.0%2B-blue)
![Architecture](https://img.shields.io/badge/Architecture-Universal%20(Apple%20Silicon%20%2B%20Intel)-black)
![7-Zip Core](https://img.shields.io/badge/7--Zip%20Core-26.06-brightgreen)
![Languages](https://img.shields.io/badge/UI%20Languages-95-orange)

</div>

---

## Overview

**D7-ZIP Classical** brings the familiar efficiency and layout of Windows **7-Zip File Manager** to macOS as a lightweight, native SwiftUI + AppKit application powered directly by the official **7-Zip 26.06** C++ engine.

Whether you want full dual-pane archive management (`F9`), instant Finder right-click compression/extraction without popping up the full manager window, or archives that open reliably on Windows without errors or garbled filenames, D7-ZIP Classical stays faithful to 7-Zip while respecting macOS conventions.

## Why Choose D7-ZIP Classical? (Windows Built-In Extractor Ready)

> [!TIP]
> **Fixes macOS ZIP Archives Failing in Windows Built-In "Extract All"**
> A widely reported macOS pain point is that `.zip` files created by macOS's built-in Archive Utility often fail to extract in Windows 10/11 File Explorer's built-in extractor (showing compressed folder errors, missing entries, or garbled non-ASCII filenames) and clutter folders with `__MACOSX` / `._*` junk files.
>
> **D7-ZIP Classical is specifically tuned and tested for 100% Windows compatibility:**
> - Packs `.zip` using the official **7-Zip 26.06** engine with strict **UTF-8 filename flags (`-mcu=on`, PKZIP Bit 11)** and standard **Deflate**.
> - Automatically excludes **`__MACOSX`, `.DS_Store`, and `._*`** Apple metadata by default.
> - Supports **ZipCrypto (Windows Compatible)** encryption alongside AES-256, verified to extract cleanly via Windows' built-in ZIP extractor with intact filenames.

## Screenshots

<table>
  <tr>
    <td width="58%" align="center">
      <img src="file-manager.png" alt="D7-ZIP Classical Dual-Panel File Manager" /><br />
      <sub><b>Dual-Panel File Manager (F9)</b></sub>
    </td>
    <td width="42%" align="center">
      <img src="add-to-archive.png" alt="Add to Archive Dialog" /><br />
      <sub><b>Add to Archive Dialog</b></sub>
    </td>
  </tr>
</table>

## Key Features

- **Official 7-Zip 26.06 Core (`arm64` + `x86_64`)**: Embedded statically as a Universal binary with no external CLI wrapper dependencies.
- **Classic 7-Zip File Manager UI**:
  - Single-panel or side-by-side **2-Panel mode (`F9`)** with classic Copy (`F5`), Move (`F6`), Rename (`F2`), Quick Look (`F3`), Edit (`F4`), Create Folder (`F7`), Properties (`Cmd+I`), and Navigation History.
  - Archive browsing, updating, adding, deleting, renaming, commenting, and archive integrity verification (**Test Archive**).
- **Finder Right-Click Extension & macOS Services**:
  - Context menu actions directly in Finder: **Open Archive**, **Extract Here**, **Extract Files...**, **Extract to `"<Archive>/"`**, **Add to Archive...**, **Test Archive**, **Convert RAR to 7z/ZIP...**, and **CRC/SHA Checksums**.
  - Utility actions (*Extract Here*, *Test Archive*, *Add to Archive...*, *Extract Files...*) open cleanly in a compact standalone dialog/progress window without popping up the full File Manager.
  - Configurable submenu cascading and per-item visibility in **Settings → Finder & Context Menu**.
- **Comprehensive Archive Format Support**:
  - **Create**: `7z`, `zip`, `tar`, `gzip`, `bzip2`, `xz` (LZMA2, LZMA, PPMd, BZip2, Deflate, Deflate64, Copy, AES-256 / ZipCrypto, filename encryption, solid blocks, multi-threading, and split volumes).
  - **Open & Extract**: `7z`, `zip`, `rar` / `rar5`, `tar`, `gz`, `bz2`, `xz`, `tgz`, `cab`, `iso`, split `.001`, and more.
- **Built-in 7-Zip Utilities**:
  - **CPU Benchmark** (multi-threaded 7-Zip compression/decompression rating)
  - **Split File & Combine Files** (`.001` multi-volume support)
  - **CRC32 / CRC64 / SHA-1 / SHA-256 Checksum Calculator**
  - **File Associations Manager** to set D7Z as default handler for selected archive extensions
  - **Optional Update Check** via GitHub Releases (can be toggled on/off in **Settings → General & Interface**).
- **Sandbox-Safe Permission Recovery**:
  - Opens directly in `~/Downloads` (left) and `~/Desktop` (right), remembers persistent security-scoped folder access bookmarks, and prompts for folder authorization mid-task without aborting your workflow.
- **95 Interface Languages**:
  - Curated support for English, 简体中文, 繁體中文（台灣）, 繁體中文（香港）, 粵語（繁體）, 日本語, plus **89** additional languages imported from the official Windows 7-Zip `Lang/` pack.

## System Requirements

- **macOS 14.0 (Sonoma)** or later
- **Apple Silicon** (`arm64`) or **Intel** (`x86_64`) Mac

## Installation (DMG Release)

1. Download the latest `D7-ZIP-Classical.dmg` from [GitHub Releases](https://github.com/vicrtang/D7-ZIP-Classical/releases).
2. Open the `.dmg` and drag **D7Z.app** into **Applications**.
3. **First launch (if unsigned / ad-hoc signed before Apple Notarization)**:
   - Double-click **D7Z.app** once and dismiss the Gatekeeper prompt.
   - Open **System Settings → Privacy & Security**, scroll down to **Security**, and click **Open Anyway**.
   - Alternatively, run in Terminal:
     ```bash
     xattr -cr /Applications/D7Z.app
     ```
4. **Enable Finder Right-Click Menu**:
   - Open **System Settings → Privacy & Security → Extensions → Added Extensions** (or **General → Login Items & Extensions → Finder Extensions** on newer macOS) and enable **D7ZFinderExtension**.

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `F2` | Rename item |
| `F3` | View (Quick Look or custom viewer) |
| `F4` | Edit (TextEdit or custom editor) |
| `F5` | Copy To... |
| `F6` | Move To... |
| `F7` | Create Folder |
| `F9` | Toggle 2-Panel mode |
| `Tab` | Switch active panel (in 2-Panel mode) |
| `Backspace` / `Cmd+↑` | Up One Level |
| `Cmd+R` | Refresh |
| `Cmd+I` | Properties |
| `Cmd+,` | Open Settings |

## Localization

- You can override the app language anytime in **macOS System Settings → General → Language & Region → Applications**.

## Feedback & Issues

- Found a bug or have a feature request? Please open an issue on [GitHub Issues](https://github.com/vicrtang/D7-ZIP-Classical/issues).

## License & Acknowledgments

- **7-Zip Core**: Copyright © 1999–2026 Igor Pavlov ([github.com/ip7z/7zip](https://github.com/ip7z/7zip)). Licensed under the **GNU LGPL v2.1+** (with the unRAR license restriction on `CPP/7zip/Compress/Rar*`, BSD 3-clause for `LzfseDecoder.cpp` & `ZstdDec.c`, and BSD 2-clause for `Xxh64.c`). See [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt) and [7-Zip License](https://www.7-zip.org/license.txt).
- **Language Packs**: Derived from the official & community Windows 7-Zip `Lang/` translations.
