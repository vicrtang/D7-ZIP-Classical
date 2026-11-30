<div align="center">

<img src="appicon-256.png" width="96" height="96" alt="D7-ZIP Classical アイコン" />

# D7-ZIP Classical

**Igor Pavlov 氏による公式 7-Zip C++ コア（`26.06`）をベースにした、ネイティブ macOS アーカイバ＆クラシック 2 ペインファイルマネージャー。**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [粵語（廣東話）](README.yue.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md) · [العربية](README.ar.md)<br />
[বাংলা](README.bn.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [اردو](README.ur.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md)

![Platform](https://img.shields.io/badge/macOS-14.0%2B-blue)
![Architecture](https://img.shields.io/badge/アーキテクチャ-Universal%20(Apple%20Silicon%20%2B%20Intel)-black)
![7-Zip Core](https://img.shields.io/badge/7--Zip%20コア-26.06-brightgreen)
![Languages](https://img.shields.io/badge/対応言語-95%20言語-orange)

</div>

---

## 概要

**D7-ZIP Classical** は、Windows 版 **7-Zip File Manager** の軽快な操作性とクラシックな 2 ペイン表示を macOS へ移植した、SwiftUI + AppKit 製ネイティブアプリケーションです。公式 **7-Zip 26.06** C++ エンジンを静的リンクしており、外部コマンドラインツールなしで動作します。

2 ペイン画面（`F9`）での書庫編集や、Finder 右クリックからメイン画面を開かずに完結する「ここに展開」「書庫に追加」「書庫の整合性を検証」に加え、Windows 標準の展開機能でもエラーや文字化けが起きないアーカイブ作成に対応しています。

## なぜ D7-ZIP Classical なのか？（Windows 標準解凍との完全互換）

> [!TIP]
> **macOS で作成した ZIP が Windows 標準の「すべて展開」で開けない問題を解消**
> macOS 標準のアーカイブユーティリティで作成した `.zip` を Windows 10/11 のエクスプローラー標準機能で解凍しようとすると、エラーで展開できない・日本語ファイル名が文字化けする・`__MACOSX` や `._*` が大量に出るといった報告が多くあります。
>
> **D7-ZIP Classical は Windows 互換性を重視して最適化・検証済みです：**
> - 公式 **7-Zip 26.06** コアで **厳格な UTF-8 ファイル名フラグ（`-mcu=on` / PKZIP Bit 11）** と標準 **Deflate** を用いて `.zip` を生成。
> - **`__MACOSX`、`.DS_Store`、`._*`** などの macOS メタデータをデフォルトで自動除外。
> - AES-256 に加え **ZipCrypto（Windows 互換）** 暗号化にも対応し、**Windows 標準の ZIP 展開機能でエラーなく文字化けゼロで解凍できることを確認済み**です。

## スクリーンショット

<table>
  <tr>
    <td width="58%" align="center">
      <img src="file-manager.png" alt="D7-ZIP Classical 2ペインファイルマネージャー" /><br />
      <sub><b>クラシック 2 ペイン表示（F9）</b></sub>
    </td>
    <td width="42%" align="center">
      <img src="add-to-archive.png" alt="書庫に追加ダイアログ" /><br />
      <sub><b>書庫に追加ダイアログ</b></sub>
    </td>
  </tr>
</table>

## 主な機能

- **公式 7-Zip 26.06 コア内蔵（Universal バイナリ）**：Apple Silicon（`arm64`）および Intel（`x86_64`）の両方にネイティブ対応。
- **クラシック 7-Zip File Manager UI**：
  - シングルペイン / **2 ペインモード（`F9`）** を切り替え可能。`F2`（名前の変更）、`F3`（Quick Look / 外部ビューア）、`F4`（テキストエディット / 外部エディタ）、`F5`（コピー）、`F6`（移動）、`F7`（フォルダ作成）、`Cmd+I`（プロパティ）、フォルダ履歴に対応。
  - 書庫内の閲覧、追加、更新、削除、名前変更、コメント編集、および **書庫の整合性テスト（Test Archive）** に対応。
- **Finder 右クリック拡張機能 & macOS サービス**：
  - Finder のコンテキストメニューから **書庫を開く / ここに展開 / ファイルを展開... / `"<Archive>/"` に展開 / 書庫に追加... / 書庫の整合性を検証 / RAR を 7z/ZIP に変換... / チェックサム計算** を直接実行可能。
  - 右クリックからの単発操作は独立したコンパクトなダイアログ／進捗ウィンドウのみを開き、不要なメインウィンドウを表示しません。
  - **設定 → Finder とコンテキストメニュー** からサブメニュー階層化や表示項目のオン／オフを切り替え可能。
- **幅広いアーカイブ形式への対応**：
  - **作成対応形式**：`7z`, `zip`, `tar`, `gzip`, `bzip2`, `xz`（LZMA2 / LZMA / PPMd / BZip2 / Deflate / Deflate64 / Copy、AES-256 / ZipCrypto 暗号化、7z ファイル名暗号化、ソリッドブロック、マルチスレッド、分割ボリューム対応）。
  - **展開・閲覧対応形式**：`7z`, `zip`, `rar` / `rar5`, `tar`, `gz`, `bz2`, `xz`, `tgz`, `cab`, `iso`, 分割 `.001` など。
- **内蔵ユーティリティ**：
  - **CPU ベンチマーク**：7-Zip コアによるマルチスレッド圧縮・展開速度テスト。
  - **ファイル分割・結合**：`.001` 分割ボリュームの作成および結合。
  - **チェックサム計算**：CRC32 / CRC64 / SHA-1 / SHA-256。
  - **ファイルの関連付け**：`.7z` / `.rar` / `.zip` などの既定アプリとして D7Z を登録。
  - **アップデート確認（任意）**：GitHub Releases から最新版の有無を確認（**設定 → 一般とインターフェース** でオン／オフ可能）。
- **macOS サンドボックス対応のスムーズなフォルダ権限管理**：
  - 初期フォルダとして `~/Downloads` および `~/Desktop` を直接開き、認可済みフォルダのセキュリティスコープ付きブックマークを保存します。作業中に権限が不足したフォルダもその場で許可を求めて処理を継続できます。
- **95 言語の UI ローカライズ**：
  - 日本語・英語・簡体字中国語・繁体字中国語（台湾／香港）・広東語に加え、Windows 版 7-Zip `Lang/` 由来の **89** 言語を含む計 **95 言語** に対応。

## 動作環境

- **macOS 14.0 (Sonoma)** 以降
- **Apple Silicon** または **Intel** Mac

## インストール方法（DMG 版）

1. [GitHub Releases](https://github.com/vicrtang/D7-ZIP-Classical/releases) から最新の `D7-ZIP-Classical.dmg` をダウンロードします。
2. `.dmg` を開き、**D7Z.app** を **Applications（アプリケーション）** フォルダへドラッグ＆ドロップします。
3. **初回起動時の注意（Apple 公証なしのビルドの場合）**：
   - `/Applications/D7Z.app` を一度ダブルクリックして警告ダイアログを閉じます。
   - **システム設定 → プライバシーとセキュリティ** の下部「セキュリティ」から **このまま開く（Open Anyway）** をクリックしてください。
   - またはターミナルで以下を実行して隔離属性を解除できます：
     ```bash
     xattr -cr /Applications/D7Z.app
     ```
4. **Finder 右クリックメニューの有効化**：
   - **システム設定 → プライバシーとセキュリティ → 機能拡張 → 追加された機能拡張**（または **一般 → ログイン項目と機能拡張 → Finder 機能拡張**）で **D7ZFinderExtension** をオンにします。

## 主なショートカットキー

| キー | 動作 |
| :--- | :--- |
| `F2` | 名前の変更 |
| `F3` | 表示（Quick Look または外部ビューア） |
| `F4` | 編集（テキストエディットまたは外部エディタ） |
| `F5` | コピー... |
| `F6` | 移動... |
| `F7` | フォルダの作成 |
| `F9` | 2 ペイン表示の切り替え |
| `Tab` | アクティブペインの切り替え |
| `Backspace` / `Cmd+↑` | 1 つ上のフォルダへ |
| `Cmd+R` | 最新情報に更新 |
| `Cmd+I` | プロパティ |
| `Cmd+,` | 設定を開く |

## 言語切り替え

- アプリ単位の言語変更は **システム設定 → 一般 → 言語と地域 → アプリケーション** から設定できます。

## バグ報告・要望

- 不具合やご要望は [GitHub Issues](https://github.com/vicrtang/D7-ZIP-Classical/issues) よりお知らせください。

## ライセンスと謝辞

- **7-Zip コア**：Copyright © 1999–2026 Igor Pavlov（[github.com/ip7z/7zip](https://github.com/ip7z/7zip)）。**GNU LGPL v2.1+** に基づきライセンスされています（`CPP/7zip/Compress/Rar*` には unRAR ライセンス制限が適用され、`LzfseDecoder.cpp` / `ZstdDec.c` は BSD 3-Clause、`Xxh64.c` は BSD 2-Clause です）。詳細は [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt) および [7-Zip License](https://www.7-zip.org/license.txt) をご覧ください。
- **言語リソース**：Windows 版 7-Zip 公式・コミュニティ `Lang/` 翻訳データを基に統合しています。
