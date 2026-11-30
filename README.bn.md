<div align="center">

<img src="appicon-256.png" width="96" height="96" alt="D7-ZIP Classical আইকন" />

# D7-ZIP Classical

**ইগর পাভলভের অফিসিয়াল 7-Zip C++ কোর (`26.06`)-এর উপর সরাসরি নির্মিত macOS-এর জন্য একটি নেটিভ আর্কাইভ ম্যানেজার ও ক্লাসিক ডুয়াল-প্যানেল ফাইল ব্রাউজার।**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [粵語（廣東話）](README.yue.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md) · [العربية](README.ar.md)<br />
[বাংলা](README.bn.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [اردو](README.ur.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md)

![Platform](https://img.shields.io/badge/macOS-14.0%2B-blue)
![Architecture](https://img.shields.io/badge/Architecture-Universal%20(Apple%20Silicon%20%2B%20Intel)-black)
![7-Zip Core](https://img.shields.io/badge/7--Zip%20Core-26.06-brightgreen)
![Languages](https://img.shields.io/badge/Languages-95-orange)

</div>

---

## পরিচিতি

**D7-ZIP Classical** উইন্ডোজের জনপ্রিয় **7-Zip File Manager**-এর গতি এবং ক্লাসিক ডুয়াল-প্যানেল লেআউটকে macOS-এ নিয়ে এসেছে একটি হালকা ও নেটিভ SwiftUI + AppKit অ্যাপ হিসেবে, যা সরাসরি অফিসিয়াল **7-Zip 26.06** C++ ইঞ্জিন দ্বারা পরিচালিত।

## কেন D7-ZIP Classical বেছে নেবেন? (Windows বিল্ট-ইন এক্সট্র্যাক্টরের সাথে ১০০% সামঞ্জস্যপূর্ণ)

> [!TIP]
> **Windows-এ macOS ZIP ফাইল এক্সট্র্যাক্ট না হওয়ার সমস্যার সমাধান**
> সম্প্রতি বহু ব্যবহারকারী জানিয়েছেন যে macOS-এর নিজস্ব আর্কাইভ ইউটিলিটি দিয়ে তৈরি `.zip` ফাইল Windows 10/11-এর বিল্ট-ইন "Extract All" দিয়ে খুলতে গেলে এরর দেখায়, ফাইলের নাম নষ্ট হয়ে যায় বা `__MACOSX` ও `._*` অপ্রয়োজনীয় ফাইল তৈরি হয়।
>
> **Windows-এর সাথে নির্ভুল সামঞ্জস্যের জন্য D7-ZIP Classical বিশেষভাবে অপ্টিমাইজ ও পরীক্ষিত:**
> - অফিসিয়াল **7-Zip 26.06** ইঞ্জিনে কঠোর **UTF-8 ফাইলের নাম ফ্ল্যাগ (`-mcu=on`, PKZIP Bit 11)** এবং স্ট্যান্ডার্ড **Deflate** ব্যবহার করে `.zip` তৈরি করে।
> - ডিফল্টভাবে **`__MACOSX`**, **`.DS_Store`** এবং **`._*`** মেটাডেটা স্বয়ংক্রিয়ভাবে বাদ দেয়।
> - AES-256-এর পাশাপাশি **ZipCrypto (Windows Compatible)** এনক্রিপশন সমর্থন করে — Windows File Explorer-এর নিজস্ব এক্সট্র্যাক্টরে কোনো ত্রুটি ছাড়াই পরীক্ষিত।

## স্ক্রিনশট

<table>
  <tr>
    <td width="58%" align="center">
      <img src="file-manager.png" alt="ডুয়াল-প্যানেল ফাইল ম্যানেজার" /><br />
      <sub><b>ক্লাসিক ২-প্যানেল মোড (F9)</b></sub>
    </td>
    <td width="42%" align="center">
      <img src="add-to-archive.png" alt="আর্কাইভে যোগ করুন ডায়ালগ" /><br />
      <sub><b>কম্প্রেশন অপশন</b></sub>
    </td>
  </tr>
</table>

## প্রধান বৈশিষ্ট্যসমূহ

- **অফিসিয়াল 7-Zip 26.06 ইউনিভার্সাল কোর (`arm64` + `x86_64`)** কোনো বাহ্যিক CLI নির্ভরতা ছাড়াই।
- **ক্লাসিক 7-Zip UI**: একক বা **২-প্যানেল (`F9`)**, `F2`–`F7` শর্টকাট, Quick Look (`F3`), প্রোপার্টিজ (`Cmd+I`), এবং **Test Archive** যাচাইকরণ।
- **Finder রাইট-ক্লিক এক্সটেনশন**: Finder থেকেই সরাসরি **Extract Here**, **Extract Files...**, **Add to Archive...**, **Test Archive**, **RAR থেকে 7z/ZIP রূপান্তর**, ও **CRC/SHA চেকসাম** — মূল উইন্ডো না খুলেই কাজ সম্পন্ন হয়।
- **সমর্থিত ফরম্যাট**: তৈরি: `7z`, `zip`, `tar`, `gzip`, `bzip2`, `xz`; খোলা ও এক্সট্র্যাক্ট: `7z`, `zip`, `rar` / `rar5`, `tar`, `gz`, `bz2`, `xz`, `tgz`, `cab`, `iso`, `.001` ইত্যাদি।
- **বিল্ট-ইন টুলস**: CPU বেঞ্চমার্ক, ফাইল স্প্লিট/কম্বাইন, চেকসাম ক্যালকুলেটর, ফাইল অ্যাসোসিয়েশন এবং **ঐচ্ছিক আপডেট চেক** (সেটিংস থেকে বন্ধ/চালু করা যায়)।
- **৯৫টি ভাষার ইন্টারফেস** (অফিসিয়াল 7-Zip ভাষা প্যাক থেকে)।

## সিস্টেমের প্রয়োজনীয়তা ও ইনস্টলেশন

- **macOS 14.0 (Sonoma)** বা তার পরবর্তী (`Apple Silicon` / `Intel`)।
- [GitHub Releases](https://github.com/vicrtang/D7-ZIP-Classical/releases) থেকে `D7-ZIP-Classical.dmg` ডাউনলোড করে **D7Z.app** কে **Applications**-এ টেনে আনুন।
- প্রথমবার খোলার সময় (Apple Notarized না হলে): **System Settings → Privacy & Security → Open Anyway** চাপুন অথবা টার্মিনালে `xattr -cr /Applications/D7Z.app` চালান, এবং Extensions-এ **D7ZFinderExtension** সক্রিয় করুন।

## লাইসেন্স

- **7-Zip Core**: Copyright © 1999–2026 Igor Pavlov ([github.com/ip7z/7zip](https://github.com/ip7z/7zip)), **GNU LGPL v2.1+** এর অধীনে (`Rar*`-এ unRAR সীমাবদ্ধতা এবং LZFSE/ZSTD/XXH64-এ BSD লাইসেন্স প্রযোজ্য)। দেখুন [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt) ও [7-Zip License](https://www.7-zip.org/license.txt)।
