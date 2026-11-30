<div align="center">

<img src="appicon-256.png" width="96" height="96" alt="D7-ZIP Classical آئیکن" />

# D7-ZIP Classical

**ایگور پاولوف کے آفیشل 7-Zip C++ کور (`26.06`) پر مبنی macOS کے لیے ایک نیٹیو آرکائیو مینیجر اور کلاسک ڈوئل پینل فائل براؤزر۔**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [粵語（廣東話）](README.yue.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md) · [العربية](README.ar.md)<br />
[বাংলা](README.bn.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [اردو](README.ur.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md)

![Platform](https://img.shields.io/badge/macOS-14.0%2B-blue)
![Architecture](https://img.shields.io/badge/Architecture-Universal%20(Apple%20Silicon%20%2B%20Intel)-black)
![7-Zip Core](https://img.shields.io/badge/7--Zip%20Core-26.06-brightgreen)
![Languages](https://img.shields.io/badge/Languages-95-orange)

</div>

---

<div dir="rtl">

## تعارف

**D7-ZIP Classical** ونڈوز کے مشہور **7-Zip File Manager** کی رفتار اور کلاسیکی دو پینل لے آؤٹ کو macOS پر ایک ہلکی پھلکی نیٹیو SwiftUI + AppKit ایپ کی صورت میں لاتا ہے، جو براہِ راست آفیشل **7-Zip 26.06** C++ انجن پر چلتی ہے۔

## D7-ZIP Classical کیوں منتخب کریں؟ (Windows کے بلٹ اِن ایکسٹریکٹر کے ساتھ 100% مطابقت)

> [!TIP]
> **Windows میں macOS کی ZIP فائلوں کے نہ کھلنے کے مسئلے کا مکمل حل**
> حال ہی میں بڑی تعداد میں صارفین نے رپورٹ کیا ہے کہ macOS کی بلٹ اِن آرکائیو یوٹیلیٹی سے بنی `.zip` فائلیں Windows 10/11 کے بلٹ اِن "Extract All" میں اکثر ایرر دیتی ہیں، فائل کے نام خراب ہو جاتے ہیں یا `__MACOSX` اور `._*` فالتو فائلیں بن جاتی ہیں۔
>
> **D7-ZIP Classical کو Windows کے ساتھ مکمل مطابقت کے لیے خاص طور پر بہتر اور ٹیسٹ کیا گیا ہے:**
> - آفیشل **7-Zip 26.06** کور کے ذریعے سخت **UTF-8 فائل نام فلیگ (`-mcu=on`, PKZIP Bit 11)** اور معیاری **Deflate** کے ساتھ `.zip` بناتا ہے۔
> - ڈیفالٹ طور پر **`__MACOSX`**، **`.DS_Store`** اور **`._*`** میٹا ڈیٹا کو خودکار طور پر خارج کرتا ہے۔
> - AES-256 کے ساتھ **ZipCrypto (Windows Compatible)** انکرپشن کی سہولت — Windows کے اپنے بلٹ اِن ایکسٹریکٹر پر بغیر کسی خرابی کے جانچا گیا۔

</div>

## اسکرین شاٹس / Screenshots

<table>
  <tr>
    <td width="58%" align="center">
      <img src="file-manager.png" alt="ڈوئل پینل فائل مینیجر" /><br />
      <sub><b>کلاسک 2-پینل موڈ (F9)</b></sub>
    </td>
    <td width="42%" align="center">
      <img src="add-to-archive.png" alt="آرکائیو میں شامل کریں" /><br />
      <sub><b>کمپریشن کے اختیارات</b></sub>
    </td>
  </tr>
</table>

<div dir="rtl">

## اہم خصوصیات

- **آفیشل 7-Zip 26.06 یونیورسل کور (`arm64` + `x86_64`)** بغیر کسی بیرونی کمانڈ لائن ٹول کے۔
- **کلاسک 7-Zip UI**: سنگل یا **2 پینل (`F9`)**، `F2`–`F7` شارٹ کٹس، Quick Look (`F3`)، پراپرٹیز (`Cmd+I`) اور **Test Archive** جانچ۔
- **Finder رائٹ کلک ایکسٹینشن**: Finder سے براہِ راست **Extract Here**، **Extract Files...**، **Add to Archive...**، **Test Archive**، RAR کو 7z/ZIP میں تبدیلی اور CRC/SHA چیک سم، وہ بھی مین ونڈو کھولے بغیر۔
- **سپورٹ شدہ فارمیٹس**: بنانا: `7z`, `zip`, `tar`, `gzip`, `bzip2`, `xz`؛ کھولنا اور نکالنا: `7z`, `zip`, `rar` / `rar5`, `tar`, `gz`, `bz2`, `xz`, `tgz`, `cab`, `iso`, `.001` وغیرہ۔
- **بلٹ اِن ٹولز**: CPU بینچ مارک، فائل تقسیم/ضم کرنا، چیک سم کیلکولیٹر، فائل ایسوسی ایشن اور **اختیاری اپڈیٹ چیک** (سیٹنگز سے آن/آف کیا جا سکتا ہے)۔
- **95 زبانوں کی سپورٹ** (آفیشل 7-Zip لینگویج پیک سے ماخوذ)۔

## سسٹم کی ضروریات اور انسٹالیشن

- **macOS 14.0 (Sonoma)** یا جدید (`Apple Silicon` / `Intel`)۔
- [GitHub Releases](https://github.com/vicrtang/D7-ZIP-Classical/releases) سے `D7-ZIP-Classical.dmg` ڈاؤن لوڈ کریں اور **D7Z.app** کو **Applications** میں ڈریگ کریں۔
- پہلی بار چلاتے وقت (اگر Apple Notarized نہیں ہے): **System Settings → Privacy & Security → Open Anyway** استعمال کریں یا Terminal میں `xattr -cr /Applications/D7Z.app` چلائیں، اور Extensions میں **D7ZFinderExtension** آن کریں۔

## لائسنس

- **7-Zip Core**: Copyright © 1999–2026 Igor Pavlov ([github.com/ip7z/7zip](https://github.com/ip7z/7zip))، **GNU LGPL v2.1+** کے تحت (`Rar*` پر unRAR پابندی اور LZFSE/ZSTD/XXH64 پر BSD لائسنس لاگو)۔ دیکھیں [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt) اور [7-Zip License](https://www.7-zip.org/license.txt)۔

</div>
