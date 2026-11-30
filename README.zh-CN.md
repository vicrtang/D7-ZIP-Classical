<div align="center">

<img src="appicon-256.png" width="96" height="96" alt="D7-ZIP Classical 图标" />

# D7-ZIP Classical

**基于 Igor Pavlov 官方 7-Zip C++ 内核（`26.06`）打造的原生 macOS 经典压缩与双面板文件管理器。**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [粵語（廣東話）](README.yue.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md) · [العربية](README.ar.md)<br />
[বাংলা](README.bn.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [اردو](README.ur.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md)

![Platform](https://img.shields.io/badge/macOS-14.0%2B-blue)
![Architecture](https://img.shields.io/badge/架构-Universal%20(Apple%20Silicon%20%2B%20Intel)-black)
![7-Zip Core](https://img.shields.io/badge/7--Zip%20内核-26.06-brightgreen)
![Languages](https://img.shields.io/badge/界面语言-95%20种-orange)

</div>

---

## 项目简介

**D7-ZIP Classical** 将 Windows 版 **7-Zip File Manager** 经典的效率与操作习惯带到 macOS。应用采用原生 SwiftUI + AppKit 构建，并静态集成官方 **7-Zip 26.06** C++ 核心引擎，无需依赖外部命令行工具。

无论你习惯使用双面板（`F9`）高效整理与编辑压缩包，还是只想在访达（Finder）右键直接完成「解压到当前文件夹」「添加到压缩包」「校验完整性」且不弹出主界面，D7-ZIP Classical 都能兼顾经典操作与跨平台稳定性。

## 为什么选择 D7-ZIP Classical？（专为解决 Windows 原生解压失败而优化）

> [!TIP]
> **彻底告别 macOS 压缩包发给 Windows 用户打不开、报错或中文乱码**
> 近期大量用户反馈，macOS 系统自带归档工具压缩出的 `.zip` 文件在 Windows 10/11 资源管理器自带“全部解压缩”时经常报错、无法正常解压，或出现中文文件名乱码与成堆的 `__MACOSX` / `._*` 垃圾文件。
>
> **D7-ZIP Classical 针对跨平台传输做了专项优化并经过实测验证：**
> - 采用官方 **7-Zip 26.06** 内核封装 `.zip`，强制写入 **标准 UTF-8 文件名标记（`-mcu=on`，PKZIP Bit 11）** 并使用通用 **Deflate** 规范，避免系统归档器扩展头带来的兼容异常。
> - 压缩时默认自动排除 **`__MACOSX`、`.DS_Store`、`._*`** 等 macOS 隐藏元数据，解开后目录干干净净。
> - 同时支持 **ZipCrypto（Windows 兼容模式）** 与 AES-256 加密，实测可由 **Windows 系统自带解压缩功能**直接无错解压、文件名完整不乱码。

## 界面预览

<table>
  <tr>
    <td width="58%" align="center">
      <img src="file-manager.png" alt="D7-ZIP Classical 双面板文件管理器" /><br />
      <sub><b>经典双面板文件管理器（F9）</b></sub>
    </td>
    <td width="42%" align="center">
      <img src="add-to-archive.png" alt="添加到压缩包对话框" /><br />
      <sub><b>添加到压缩包选项</b></sub>
    </td>
  </tr>
</table>

## 核心特性

- **官方 7-Zip 26.06 原生内核（通用架构）**：同时支持 Apple Silicon（`arm64`）与 Intel（`x86_64`），开箱即用。
- **经典 7-Zip File Manager 文件管理器**：
  - 支持单栏 / **双面板模式（`F9`）**，提供完整快捷键操作：重命名（`F2`）、快速预览（`F3`）、编辑（`F4`）、复制（`F5`）、移动（`F6`）、新建文件夹（`F7`）、属性（`Cmd+I`）及路径历史记录。
  - 支持压缩包内直接浏览、添加、更新、删除、重命名、注释及 **校验压缩包完整性（Test Archive）**。
- **Finder 右键扩展 & macOS 系统服务**：
  - 在 Finder 中右键文件或文件夹即可调用：**打开压缩包**、**解压到当前文件夹**、**解压文件...**、**解压到 `"<Archive>/"`**、**添加到压缩包...**、**校验压缩包完整性**、**转换 RAR 为 7z/ZIP...**、**CRC/SHA 校验和**。
  - 执行「解压到当前文件夹」「压缩」「校验」等右键快捷操作时，仅以轻量级独立弹窗/进度窗口运行，**不会**多余打开主文件管理器窗口。
  - 可在 **设置 → Finder 与右键菜单** 中自定义二级折叠菜单及各菜单项开关。
- **全能压缩与解压格式**：
  - **支持创建**：`7z`、`zip`、`tar`、`gzip`、`bzip2`、`xz`（支持 LZMA2 / LZMA / PPMd / BZip2 / Deflate / Deflate64 / 仅存储、AES-256 / ZipCrypto 加密、7z 文件名加密、固实压缩、多线程及分卷压缩）。
  - **支持打开与解压**：`7z`、`zip`、`rar` / `rar5`、`tar`、`gz`、`bz2`、`xz`、`tgz`、`cab`、`iso`、分卷 `.001` 等格式。
- **内置实用工具**：
  - **CPU 基准测试（Benchmark）**：基于 7-Zip 内核测试多线程压缩与解压性能。
  - **分割与合并文件**：支持 `.001` 分卷切割与合并。
  - **校验和计算**：支持 CRC32 / CRC64 / SHA-1 / SHA-256。
  - **文件关联管理**：一键将 `.7z`、`.rar`、`.zip` 等格式设为 D7Z 默认打开方式。
  - **可选更新检测**：支持检测 GitHub Releases 新版本（可在 **设置 → 常规与界面** 中自由开启或关闭）。
- **针对 macOS 沙盒的流畅权限引导**：
  - 默认直接打开 `~/Downloads` 与 `~/Desktop`，自动持久化保存已授权文件夹的安全书签；遇到未授权目录时可当场弹窗授权并无缝续跑当前压缩/解压任务。
- **支持 95 种界面语言**：
  - 在精校 **简体中文 / 香港繁体 / 台湾繁体 / 繁体粤语 / 英文 / 日文** 的基础上，完整引入 Windows 7-Zip `Lang/` 官方与社区语言包中的 **89** 种语言（共 95 种）。

## 系统要求

- **macOS 14.0 (Sonoma)** 及以上版本
- **Apple Silicon**（M 系列）或 **Intel** Mac

## 安装指南（DMG 版本）

1. 前往 [GitHub Releases](https://github.com/vicrtang/D7-ZIP-Classical/releases) 下载最新的 `D7-ZIP-Classical.dmg`。
2. 打开 `.dmg`，将 **D7Z.app** 拖入右侧的 **Applications（应用程序）** 文件夹。
3. **首次打开说明（如尚未购买 Apple 开发者证书公证）**：
   - 先双击打开一次 `/Applications/D7Z.app`，弹出安全提示后点击取消/完成。
   - 打开 **系统设置 → 隐私与安全性**，滑到页面下方“安全性”区域，点击 **仍要打开（Open Anyway）**。
   - 也可直接在「终端」中执行一行命令解除隔离标签：
     ```bash
     xattr -cr /Applications/D7Z.app
     ```
4. **启用 Finder 右键菜单**：
   - 前往 **系统设置 → 隐私与安全性 → 扩展 → 已添加的扩展**（或新版系统的 **通用 → 登录项与扩展 → 访达扩展**），勾选开启 **D7ZFinderExtension**。

## 常用快捷键

| 快捷键 | 功能 |
| :--- | :--- |
| `F2` | 重命名 |
| `F3` | 预览（macOS 快速查看 / 自定义查看器） |
| `F4` | 编辑（TextEdit / 自定义编辑器） |
| `F5` | 复制到... |
| `F6` | 移动到... |
| `F7` | 新建文件夹 |
| `F9` | 切换单/双面板模式 |
| `Tab` | 在双面板间切换焦点 |
| `Backspace` / `Cmd+↑` | 返回上一级 |
| `Cmd+R` | 刷新列表 |
| `Cmd+I` | 查看属性 |
| `Cmd+,` | 打开设置 |

## 多语言切换

- 如需单独指定应用语言，可在 **系统设置 → 通用 → 语言与地区 → 应用程序** 中为 `D7Z` 单独设置首选语言。

## 问题反馈

- 如遇到 Bug 或有功能建议，欢迎前往 [GitHub Issues](https://github.com/vicrtang/D7-ZIP-Classical/issues) 提交反馈。

## 开源协议与致谢

- **7-Zip 核心引擎**：Copyright © 1999–2026 Igor Pavlov（[github.com/ip7z/7zip](https://github.com/ip7z/7zip)），遵循 **GNU LGPL v2.1+**（其中 `CPP/7zip/Compress/Rar*` 附带 unRAR 协议限制，`LzfseDecoder.cpp` 与 `ZstdDec.c` 遵循 BSD 3-Clause，`Xxh64.c` 遵循 BSD 2-Clause），详情参见 [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt) 与 [7-Zip License](https://www.7-zip.org/license.txt)。
- **多语言包**：基于 Windows 版 7-Zip 官方及社区 `Lang/` 翻译资源整理适配。
