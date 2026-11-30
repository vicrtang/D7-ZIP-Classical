<div align="center">

<img src="appicon-256.png" width="96" height="96" alt="أيقونة D7-ZIP Classical" />

# D7-ZIP Classical

**مدير أرشيف أصلي لنظام macOS ومتصفح ملفات كلاسيكي ثنائي اللوحة مبني مباشرة على نواة 7-Zip C++ الرسمية (`26.06`) من Igor Pavlov.**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [粵語（廣東話）](README.yue.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md) · [العربية](README.ar.md)<br />
[বাংলা](README.bn.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [اردو](README.ur.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md)

![Platform](https://img.shields.io/badge/macOS-14.0%2B-blue)
![Architecture](https://img.shields.io/badge/Architecture-Universal%20(Apple%20Silicon%20%2B%20Intel)-black)
![7-Zip Core](https://img.shields.io/badge/7--Zip%20Core-26.06-brightgreen)
![Languages](https://img.shields.io/badge/Languages-95-orange)

</div>

---

<div dir="rtl">

## نظرة عامة

يجلب **D7-ZIP Classical** سرعة وتصميم **7-Zip File Manager** الكلاسيكي من Windows إلى نظام macOS كتطبيق أصلي خفيف مبني بـ SwiftUI + AppKit ومزود مباشرة بمحرك **7-Zip 26.06** الرسمي بلغة C++.

## لماذا D7-ZIP Classical؟ (توافق تام مع أداة فك الضغط المدمجة في Windows)

> [!TIP]
> **يحل مشكلة فشل ملفات ZIP المنشأة على macOS عند فتحها بأداة Windows الافتراضية**
> أبلغ العديد من المستخدمين مؤخراً أن ملفات `.zip` المنشأة بأداة الأرشفة المدمجة في macOS تفشل غالباً عند فك ضغطها بأداة «استخراج الكل» في Windows 10/11، أو تظهر بأسماء مشوهة ومجلدات غير مرغوبة مثل `__MACOSX` و`._*`.
>
> **تم ضبط D7-ZIP Classical واختباره لضمان التوافق الكامل مع Windows:**
> - يضغط ملفات `.zip` عبر محرك **7-Zip 26.06** الرسمي مع فرض ترميز **UTF-8 (`-mcu=on` / PKZIP Bit 11)** وخوارزمية **Deflate** القياسية.
> - يستبعد تلقائياً ملفات البيانات الوصفية لنظام macOS (**`__MACOSX`** و**`.DS_Store`** و**`._*`**).
> - يدعم تشفير **ZipCrypto (المتوافق مع Windows)** بجانب AES-256، ومختبر للعمل بسلاسة تامة مع مستكشف ملفات Windows دون أخطاء.

</div>

## لقطات الشاشة / Screenshots

<table>
  <tr>
    <td width="58%" align="center">
      <img src="file-manager.png" alt="مدير الملفات ثنائي اللوحة" /><br />
      <sub><b>وضع اللوحتين الكلاسيكي (F9)</b></sub>
    </td>
    <td width="42%" align="center">
      <img src="add-to-archive.png" alt="إضافة إلى الأرشيف" /><br />
      <sub><b>خيارات الضغط</b></sub>
    </td>
  </tr>
</table>

<div dir="rtl">

## المزايا الرئيسية

- **نواة 7-Zip 26.06 الرسمية الشاملة (`arm64` + `x86_64`)** مدمجة بالكامل دون أدوات سطر أوامر خارجية.
- **واجهة 7-Zip الكلاسيكية**: لوحة واحدة أو **لوحتان (`F9`)**، واختصارات `F2`–`F7`، والمعاينة السريعة (`F3`)، والخصائص (`Cmd+I`)، وفحص سلامة الأرشيف (**Test Archive**).
- **إضافة النقر بزر الفأرة الأيمن في Finder**: استخراج هنا، استخراج الملفات، إضافة إلى الأرشيف، فحص الأرشيف، تحويل RAR إلى 7z/ZIP، وحساب CRC/SHA في نافذة مستقلة خفيفة دون فتح النافذة الرئيسية.
- **الصيغ المدعومة**: إنشاء `7z` و`zip` و`tar` و`gzip` و`bzip2` و`xz`؛ وفتح وفك ضغط `7z` و`zip` و`rar`/`rar5` و`tar` و`gz` و`bz2` و`xz` و`tgz` و`cab` و`iso` والأجزاء المقسمة `.001` وغيرها.
- **أدوات مدمجة**: اختبار أداء المعالج (Benchmark)، تقسيم ودمج الملفات، حاسبة التحقق، ربط الملفات، و**فحص اختياري للتحديثات** عبر GitHub Releases (يمكن تعطيله من الإعدادات).
- **دعم 95 لغة واجهة** مستوردة من حزم لغات 7-Zip الرسمية.

## المتطلبات والتثبيت

- **macOS 14.0 (Sonoma)** أو أحدث (`Apple Silicon` أو `Intel`).
- نزّل `D7-ZIP-Classical.dmg` من [GitHub Releases](https://github.com/vicrtang/D7-ZIP-Classical/releases) واسحب **D7Z.app** إلى **Applications**.
- عند التشغيل الأول (قبل التوثيق المدفوع من Apple): افتح **إعدادات النظام ← الخصوصية والأمان ← الفتح على أي حال** أو نفّذ `xattr -cr /Applications/D7Z.app` في Terminal، ثم فعّل **D7ZFinderExtension** من الإضافات.

## الترخيص

- **نواة 7-Zip**: حقوق النشر © 1999–2026 Igor Pavlov ([github.com/ip7z/7zip](https://github.com/ip7z/7zip)) بموجب ترخيص **GNU LGPL v2.1+** (مع قيود unRAR على `Rar*` وترخيص BSD على وحدات LZFSE/ZSTD/XXH64). راجع [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt) و[7-Zip License](https://www.7-zip.org/license.txt).

</div>
