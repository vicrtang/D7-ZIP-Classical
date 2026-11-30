<div align="center">

<img src="appicon-256.png" width="96" height="96" alt="Значок D7-ZIP Classical" />

# D7-ZIP Classical

**Нативный архиватор и классический двухпанельный файловый менеджер для macOS на базе официального C++ ядра 7-Zip (`26.06`) от Игоря Павлова.**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [粵語（廣東話）](README.yue.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md) · [العربية](README.ar.md)<br />
[বাংলা](README.bn.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [اردو](README.ur.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md)

![Platform](https://img.shields.io/badge/macOS-14.0%2B-blue)
![Architecture](https://img.shields.io/badge/Архитектура-Universal%20(Apple%20Silicon%20%2B%20Intel)-black)
![7-Zip Core](https://img.shields.io/badge/Ядро%207--Zip-26.06-brightgreen)
![Languages](https://img.shields.io/badge/Языки-95-orange)

</div>

---

## Обзор

**D7-ZIP Classical** переносит привычную скорость и классический интерфейс **7-Zip File Manager** на macOS в виде нативного приложения на SwiftUI + AppKit со встроенным официальным C++ движком **7-Zip 26.06**.

## Почему D7-ZIP Classical? (Полная совместимость со встроенным распаковщиком Windows)

> [!TIP]
> **Решает проблему ZIP-архивов из macOS, которые не открываются в стандартном Windows**
> Многие пользователи сталкиваются с тем, что `.zip`-архивы, созданные встроенной «Утилитой архивирования» macOS, выдают ошибку во встроенном «Извлечь все» Windows 10/11, искажают имена файлов или засоряют папки файлами `__MACOSX` и `._*`.
>
> **D7-ZIP Classical специально оптимизирован и проверен для безупречной работы в Windows:**
> - Упаковывает `.zip` через официальное ядро **7-Zip 26.06** со строгим флагом **UTF-8 (`-mcu=on`, PKZIP Bit 11)** и стандартным **Deflate**.
> - Автоматически исключает метаданные Apple (**`__MACOSX`**, **`.DS_Store`**, **`._*`**) по умолчанию.
> - Поддерживает шифрование **ZipCrypto (совместимо с Windows)** и AES-256 — архивы корректно открываются стандартными средствами Windows без ошибок и кракозябр.

## Скриншоты

<table>
  <tr>
    <td width="58%" align="center">
      <img src="file-manager.png" alt="Двухпанельный файловый менеджер" /><br />
      <sub><b>Классический двухпанельный режим (F9)</b></sub>
    </td>
    <td width="42%" align="center">
      <img src="add-to-archive.png" alt="Добавить в архив" /><br />
      <sub><b>Параметры архивации</b></sub>
    </td>
  </tr>
</table>

## Основные возможности

- **Официальное ядро 7-Zip 26.06 Universal (`arm64` + `x86_64`)** без внешних CLI-зависимостей.
- **Классический интерфейс 7-Zip**: 1 или **2 панели (`F9`)**, горячие клавиши `F2`–`F7`, Quick Look (`F3`), свойства (`Cmd+I`), редактирование и проверка целостности (**Test Archive**).
- **Расширение контекстного меню Finder**: Прямой вызов (**Открыть архив**, **Распаковать здесь**, **Распаковать...**, **Добавить в архив...**, **Тестировать**, **Конвертировать RAR в 7z/ZIP...**, **CRC/SHA**) в компактном отдельном окне без лишнего открытия главного менеджера.
- **Форматы**: Создание `7z`, `zip`, `tar`, `gzip`, `bzip2`, `xz`; распаковка `7z`, `zip`, `rar` / `rar5`, `tar`, `gz`, `bz2`, `xz`, `tgz`, `cab`, `iso`, томов `.001` и др.
- **Инструменты**: Тест производительности CPU, Разбиение и объединение файлов, Контрольные суммы, Ассоциации файлов и **опциональная проверка обновлений** через GitHub Releases (можно отключить в Настройках).
- **95 языков интерфейса**, импортированных из официальных языковых пакетов 7-Zip.

## Требования и установка

- **macOS 14.0 (Sonoma)** или новее (`Apple Silicon` / `Intel`).
- Скачайте `D7-ZIP-Classical.dmg` в [GitHub Releases](https://github.com/vicrtang/D7-ZIP-Classical/releases) и перетащите **D7Z.app** в **Программы**.
- При первом запуске (сборка без нотаризации Apple) нажмите **Подтвердить вход / Открыть** в **Системные настройки → Конфиденциальность и безопасность** или выполните `xattr -cr /Applications/D7Z.app`, затем включите **D7ZFinderExtension** в **Расширения**.

## Лицензия

- **Ядро 7-Zip**: Copyright © 1999–2026 Igor Pavlov ([github.com/ip7z/7zip](https://github.com/ip7z/7zip)), лицензия **GNU LGPL v2.1+** (с ограничением unRAR для `Rar*` и BSD для LZFSE/ZSTD/XXH64). См. [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt) и [7-Zip License](https://www.7-zip.org/license.txt).
