<div align="center">

<img src="appicon-256.png" width="96" height="96" alt="D7-ZIP Classical 圖示" />

# D7-ZIP Classical

**基於 Igor Pavlov 官方 7-Zip C++ 核心（`26.06`）打造的原生 macOS 經典壓縮與雙面板檔案管理員。**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [粵語（廣東話）](README.yue.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md) · [العربية](README.ar.md)<br />
[বাংলা](README.bn.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [اردو](README.ur.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md)

![Platform](https://img.shields.io/badge/macOS-14.0%2B-blue)
![Architecture](https://img.shields.io/badge/架構-Universal%20(Apple%20Silicon%20%2B%20Intel)-black)
![7-Zip Core](https://img.shields.io/badge/7--Zip%20核心-26.06-brightgreen)
![Languages](https://img.shields.io/badge/介面語言-95%20種-orange)

</div>

---

## 專案簡介

**D7-ZIP Classical** 將 Windows 版 **7-Zip File Manager** 經典的效率與操作習慣帶到 macOS。應用程式以原生 SwiftUI + AppKit 開發，並靜態整合官方 **7-Zip 26.06** C++ 核心引擎，無需依賴任何外部命令列工具。

無論你想使用經典雙面板（`F9`）快速整理與修改壓縮檔，或是直接在 Finder 右鍵執行「解壓縮至此」「加入壓縮檔」「檢查壓縮檔完整性」而不彈出多餘的主視窗，D7-ZIP Classical 都能兼顧經典操作與跨平台相容性。

## 為什麼選擇 D7-ZIP Classical？（徹底解決 Windows 內建解壓失敗問題）

> [!TIP]
> **專治 macOS 壓縮檔傳給 Windows 用戶無法解壓或中文亂碼**
> 近期常見用戶回報：macOS 內建歸檔工具產出的 `.zip` 在 Windows 10/11 檔案總管內建「全部解壓縮」時經常失敗報錯、出現檔名亂碼，或夾帶大量 `__MACOSX` 與 `._*` 垃圾檔案。
>
> **D7-ZIP Classical 針對 Windows 內建解壓進行專項最佳化並通過實測：**
> - 透過官方 **7-Zip 26.06** 核心封裝 `.zip`，嚴格強制寫入 **標準 UTF-8 檔名旗標（`-mcu=on`，PKZIP Bit 11）** 並採用通用 **Deflate** 規範。
> - 預設自動排除 **`__MACOSX`、`.DS_Store`、`._*`** 等蘋果中繼資料，Windows 開啟後目錄乾淨俐落。
> - 支援 **ZipCrypto（Windows 相容模式）** 與 AES-256 加密，經實測均可由 **Windows 系統內建解壓功能**正常解開且中文字元不亂碼。

## 介面預覽

<table>
  <tr>
    <td width="58%" align="center">
      <img src="file-manager.png" alt="D7-ZIP Classical 雙面板檔案管理員" /><br />
      <sub><b>經典雙面板檔案管理員（F9）</b></sub>
    </td>
    <td width="42%" align="center">
      <img src="add-to-archive.png" alt="加入壓縮檔對話框" /><br />
      <sub><b>加入壓縮檔設定</b></sub>
    </td>
  </tr>
</table>

## 核心特色

- **官方 7-Zip 26.06 原生核心（Universal 通用架構）**：同時原生支援 Apple Silicon（`arm64`）與 Intel（`x86_64`）。
- **經典 7-Zip File Manager 介面**：
  - 支援單面板 / **雙面板模式（`F9`）**，內建完整鍵盤操作：重新命名（`F2`）、快速預覽（`F3`）、編輯（`F4`）、複製（`F5`）、移動（`F6`）、建立資料夾（`F7`）、屬性（`Cmd+I`）與瀏覽歷史紀錄。
  - 支援壓縮檔內直接瀏覽、加入、更新、刪除、重新命名、註解與 **檢查壓縮檔完整性（Test Archive）**。
- **Finder 右鍵擴充功能 & macOS 系統服務**：
  - 在 Finder 右鍵選單即可直接執行：**開啟壓縮檔**、**解壓縮至此**、**解壓縮檔案...**、**解壓縮至 `"<Archive>/"`**、**加入壓縮檔...**、**檢查壓縮檔完整性**、**轉換 RAR 為 7z/ZIP...**、**CRC/SHA 校驗碼**。
  - 右鍵快速操作（如解壓縮至此、壓縮、檢查完整性等）會以獨立的精簡對話框／進度視窗執行，**不會**主動彈出主檔案管理視窗。
  - 可在 **設定 → Finder 與右鍵選單** 自訂階層子選單及各操作項目的顯示開關。
- **完整壓縮與解壓格式支援**：
  - **支援建立**：`7z`、`zip`、`tar`、`gzip`、`bzip2`、`xz`（支援 LZMA2 / LZMA / PPMd / BZip2 / Deflate / Deflate64 / Copy、AES-256 / ZipCrypto 加密、7z 檔名加密、固實區塊、多執行緒與分割分卷）。
  - **支援開啟與解壓縮**：`7z`、`zip`、`rar` / `rar5`、`tar`、`gz`、`bz2`、`xz`、`tgz`、`cab`、`iso`、分割壓縮 `.001` 等格式。
- **內建實用工具**：
  - **CPU 效能測試（Benchmark）**：透過 7-Zip 核心進行多執行緒壓縮／解壓評分。
  - **分割與合併檔案**：支援 `.001` 分卷分割與還原合併。
  - **校驗碼計算**：支援 CRC32 / CRC64 / SHA-1 / SHA-256。
  - **檔案關聯設定**：一鍵將 `.7z`、`.rar`、`.zip` 等格式設為 D7Z 預設開啟程式。
  - **可選更新檢查**：支援檢查 GitHub Releases 最新版本（可於 **設定 → 一般與介面** 隨時開啟或關閉）。
- **針對 macOS 沙盒優化的權限體驗**：
  - 預設直接開啟 `~/Downloads` 與 `~/Desktop`，並記住已授權資料夾的安全書籤；操作過程中若遇未授權資料夾，會即時彈窗取得權限並繼續完成任務而不中斷。
- **支援 95 種介面語言**：
  - 內建精校 **繁體中文（台灣）／繁體中文（香港）／粵語（繁體）／簡體中文／英文／日文**，並完整收錄 Windows 7-Zip `Lang/` 官方與社群語言包的 **89** 種語言（共 95 種）。

## 系統需求

- **macOS 14.0 (Sonoma)** 或更新版本
- **Apple Silicon** 或 **Intel** Mac

## 安裝方式（DMG 版本）

1. 前往 [GitHub Releases](https://github.com/vicrtang/D7-ZIP-Classical/releases) 下載最新的 `D7-ZIP-Classical.dmg`。
2. 掛載 `.dmg` 後，將 **D7Z.app** 拖入右側的 **Applications（應用程式）** 資料夾。
3. **首次開啟說明（若發佈包尚未經 Apple 公證）**：
   - 先雙擊開啟一次 `/Applications/D7Z.app`，出現安全提示後點選取消／完成。
   - 前往 **系統設定 → 隱私權與安全性**，滑到底部「安全性」區域並點擊 **仍要打開（Open Anyway）**。
   - 亦可在「終端機」貼上執行以下命令解除系統隔離標籤：
     ```bash
     xattr -cr /Applications/D7Z.app
     ```
4. **啟用 Finder 右鍵選單**：
   - 於 **系統設定 → 隱私權與安全性 → 延伸功能 → 已加入的延伸功能**（或新版 macOS 的 **一般 → 登入項目與延伸功能 → Finder 延伸功能**）啟用 **D7ZFinderExtension**。

## 常用快捷鍵

| 快捷鍵 | 功能說明 |
| :--- | :--- |
| `F2` | 重新命名 |
| `F3` | 預覽（Quick Look 或自訂檢視器） |
| `F4` | 編輯（TextEdit 或自訂編輯器） |
| `F5` | 複製到... |
| `F6` | 移動到... |
| `F7` | 建立資料夾 |
| `F9` | 切換單／雙面板檢視 |
| `Tab` | 切換雙面板作用中視窗 |
| `Backspace` / `Cmd+↑` | 回上一層資料夾 |
| `Cmd+R` | 重新整理 |
| `Cmd+I` | 檢視屬性 |
| `Cmd+,` | 開啟設定 |

## 多語言切換

- 可於 **macOS 系統設定 → 一般 → 語言與地區 → 應用程式** 為 `D7Z` 單獨指定介面語言（如香港繁體／粵語／簡體／台灣繁體／日文／英文等）。

## 問題回報

- 若遇到 Bug 或有功能建議，歡迎前往 [GitHub Issues](https://github.com/vicrtang/D7-ZIP-Classical/issues) 回報。

## 授權條款與致謝

- **7-Zip 核心引擎**：Copyright © 1999–2026 Igor Pavlov（[github.com/ip7z/7zip](https://github.com/ip7z/7zip)），採用 **GNU LGPL v2.1+**（其中 `CPP/7zip/Compress/Rar*` 含 unRAR 授權限制，`LzfseDecoder.cpp` 與 `ZstdDec.c` 採用 BSD 3-Clause，`Xxh64.c` 採用 BSD 2-Clause），詳情請見 [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt) 與 [7-Zip License](https://www.7-zip.org/license.txt)。
- **多語言翻譯**：整合自 Windows 版 7-Zip 官方及社群 `Lang/` 語言檔。
