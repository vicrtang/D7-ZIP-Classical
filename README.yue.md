<div align="center">

<img src="appicon-256.png" width="96" height="96" alt="D7-ZIP Classical 圖示" />

# D7-ZIP Classical

**基於 Igor Pavlov 官方 7-Zip C++ 核心（`26.06`）整出嚟嘅原生 macOS 經典壓縮工具同雙面板檔案管理員。**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [粵語（廣東話）](README.yue.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md) · [العربية](README.ar.md)<br />
[বাংলা](README.bn.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [اردو](README.ur.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md)

![Platform](https://img.shields.io/badge/macOS-14.0%2B-blue)
![Architecture](https://img.shields.io/badge/架構-Universal%20(Apple%20Silicon%20%2B%20Intel)-black)
![7-Zip Core](https://img.shields.io/badge/7--Zip%20核心-26.06-brightgreen)
![Languages](https://img.shields.io/badge/介面語言-95%20種-orange)

</div>

---

## 簡介

**D7-ZIP Classical** 將 Windows 版 **7-Zip File Manager** 嗰種爽快節奏同經典雙面板操作帶到去 macOS。成隻 App 用原生 SwiftUI + AppKit 寫成，仲靜態整合埋官方 **7-Zip 26.06** C++ 核心引擎，唔使裝任何額外命令列工具就用得。

無論你想開雙面板（`F9`）慢慢執壓縮包入面啲嘢，定係純粹喺 Finder 右鍵撳一下「解壓縮到呢度」「加入壓縮檔」「檢查完整性」做完就算、唔想佢彈個主視窗出嚟阻住晒，D7-ZIP Classical 都幫你照顧得貼貼服服。

## 點解揀 D7-ZIP Classical？（專治 Windows 內建解壓失敗／亂碼）

> [!TIP]
> **徹底解決 macOS 壓縮出嚟嘅 ZIP 傳去 Windows 打開唔到或者中文變亂碼**
> 近排好多人反映，用 macOS 系統內建「壓縮」功能整出嚟嘅 `.zip` 檔，傳到 Windows 10/11 檔案總管用自帶「全部解壓縮」成日會彈錯、解唔到、中文字變亂碼，仲會夾帶一大堆 `__MACOSX` 同 `._*` 垃圾檔。
>
> **D7-ZIP Classical 針對 Windows 原生解壓做咗專門優化同實測：**
> - 用官方 **7-Zip 26.06** 核心打包 `.zip`，嚴格強制寫入 **標準 UTF-8 檔名標記（`-mcu=on`，PKZIP Bit 11）** 同通用 **Deflate** 規格。
> - 壓縮時預設自動踢走 **`__MACOSX`、`.DS_Store`、`._*`** 呢啲蘋果隱藏垃圾檔，Windows 一解開乾乾淨淨。
> - 同時支援 **ZipCrypto（Windows 相容）** 同 AES-256 加密，實測用 **Windows 系統自帶解壓工具** 可以直接順暢解開、零亂碼零報錯。

## 畫面預覽

<table>
  <tr>
    <td width="58%" align="center">
      <img src="file-manager.png" alt="D7-ZIP Classical 雙面板檔案管理員" /><br />
      <sub><b>經典雙面板檔案管理員（F9）</b></sub>
    </td>
    <td width="42%" align="center">
      <img src="add-to-archive.png" alt="加入壓縮檔視窗" /><br />
      <sub><b>加入壓縮檔設定</b></sub>
    </td>
  </tr>
</table>

## 主要功能

- **官方 7-Zip 26.06 原生核心（Universal 通用架構）**：原生同時支援 Apple Silicon（`arm64`）同 Intel（`x86_64`）Mac。
- **經典 7-Zip File Manager 介面**：
  - 支援單面板／**雙面板（`F9`）** 切換，齊晒經典快捷鍵：改名（`F2`）、快速預覽（`F3`）、編輯（`F4`）、複製（`F5`）、搬移（`F6`）、開新資料夾（`F7`）、內容屬性（`Cmd+I`）同資料夾歷史紀錄。
  - 可以直接喺壓縮包入面睇內容、加檔案、更新、刪除、改名、加註解，仲有 **檢查壓縮檔完整性（Test Archive）**。
- **Finder 右鍵擴充功能 & macOS 系統服務**：
  - 喺 Finder 對住檔案或資料夾右鍵就用得：**開啟壓縮檔**、**解壓縮到呢度**、**解壓縮檔案...**、**解壓縮到 `"<Archive>/"`**、**加入壓縮檔...**、**檢查壓縮檔完整性**、**將 RAR 轉成 7z/ZIP...**、**計 CRC/SHA 校驗碼**。
  - 右鍵快速操作（好似「解壓縮到呢度」「加入壓縮檔」「檢查完整性」）只會開一個細細哋嘅獨立對話框／進度窗做完件事，**唔會**彈個主檔案管理視窗出嚟。
  - 可以喺 **設定 → Finder 與右鍵選單** 揀要唔要摺疊成二級選單，或者逐項開關顯示。
- **齊全格式支援**：
  - **建立壓縮檔**：`7z`、`zip`、`tar`、`gzip`、`bzip2`、`xz`（支援 LZMA2 / LZMA / PPMd / BZip2 / Deflate / Deflate64 / Copy、AES-256 / ZipCrypto 加密、7z 檔名加密、固實壓縮、多線程同分割分卷）。
  - **打開與解壓**：`7z`、`zip`、`rar` / `rar5`、`tar`、`gz`、`bz2`、`xz`、`tgz`、`cab`、`iso`、分割壓縮 `.001` 等。
- **內建實用小工具**：
  - **CPU 效能測試（Benchmark）**：用 7-Zip 核心跑多線程壓縮／解壓評分。
  - **分割與合併檔案**：支援 `.001` 分卷分割同合返埋。
  - **校驗碼計算**：支援 CRC32 / CRC64 / SHA-1 / SHA-256。
  - **檔案關聯設定**：一鍵將 `.7z`、`.rar`、`.zip` 等設成 D7Z 預設打開程式。
  - **可選自動檢查更新**：連去 GitHub Releases 檢查有冇新版（可隨時喺 **設定 → 一般與介面** 關咗佢）。
- **針對 macOS 沙盒優化嘅權限體驗**：
  - 一打開就直接去到 `~/Downloads` 同 `~/Desktop`，仲會記住授權過嘅資料夾書籤；做緊任務遇到冇權限嘅資料夾會即時彈窗攞權限並繼續跑完，唔會半途斷晒。
- **支援 95 種介面語言**：
  - 內建精校 **廣東話（繁體粵語）／香港繁體／台灣繁體／簡體中文／英文／日文**，再加埋嚟自 Windows 7-Zip `Lang/` 官方同社群語言包嘅 **89** 種語言（夾埋 95 種）。

## 系統要求

- **macOS 14.0 (Sonoma)** 或以上版本
- **Apple Silicon** 或 **Intel** Mac

## 安裝步驟（DMG 版）

1. 去 [GitHub Releases](https://github.com/vicrtang/D7-ZIP-Classical/releases) 下載最新嘅 `D7-ZIP-Classical.dmg`。
2. 打開 `.dmg` 後，將 **D7Z.app** 拖去右邊 **Applications（應用程式）** 資料夾。
3. **第一次打開注意（未買 Apple 公證簽名之前）**：
   - 先雙擊打開一次 `/Applications/D7Z.app`，彈安全提示出嚟時撳取消／完成。
   - 打開 **系統設定 → 私隱與保安**，碌到最底「保安」嗰欄撳 **仍然打開（Open Anyway）**。
   - 或者直接開「終端機」貼上執行呢句命令清除隔離標籤：
     ```bash
     xattr -cr /Applications/D7Z.app
     ```
4. **開啟 Finder 右鍵選單**：
   - 去 **系統設定 → 私隱與保安 → 延伸功能 → 已加入的延伸功能**（或者新版 macOS 嘅 **一般 → 登入項目與延伸功能 → Finder 延伸功能**），剔選啟用 **D7ZFinderExtension**。

## 常用快捷鍵

| 快捷鍵 | 功能 |
| :--- | :--- |
| `F2` | 重新命名 |
| `F3` | 預覽（Quick Look 或自訂檢視器） |
| `F4` | 編輯（TextEdit 或自訂編輯器） |
| `F5` | 複製到... |
| `F6` | 移動到... |
| `F7` | 新增資料夾 |
| `F9` | 切換單／雙面板檢視 |
| `Tab` | 切換左右面板焦點 |
| `Backspace` / `Cmd+↑` | 返上一層資料夾 |
| `Cmd+R` | 重新整理 |
| `Cmd+I` | 檢視屬性 |
| `Cmd+,` | 打開設定 |

## 切換語言

- 可以喺 **macOS 系統設定 → 一般 → 語言與地區 → 應用程式** 入面，單獨指定 `D7Z` 用 **繁體中文（香港）** 或者 **粵語** 介面。

## 問題回報

- 遇到 Bug 或者有新功能建議，歡迎隨時喺 [GitHub Issues](https://github.com/vicrtang/D7-ZIP-Classical/issues) 開 post 同我哋講。

## 授權條款與鳴謝

- **7-Zip 核心引擎**：Copyright © 1999–2026 Igor Pavlov（[github.com/ip7z/7zip](https://github.com/ip7z/7zip)），採用 **GNU LGPL v2.1+**（其中 `CPP/7zip/Compress/Rar*` 附帶 unRAR 授權限制，`LzfseDecoder.cpp` 同 `ZstdDec.c` 用 BSD 3-Clause，`Xxh64.c` 用 BSD 2-Clause），詳情睇 [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt) 同 [7-Zip License](https://www.7-zip.org/license.txt)。
- **多語言翻譯**：整合自 Windows 版 7-Zip 官方同社群 `Lang/` 語言檔。
