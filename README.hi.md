<div align="center">

<img src="appicon-256.png" width="96" height="96" alt="D7-ZIP Classical आइकन" />

# D7-ZIP Classical

**इगोर पावलोव के आधिकारिक 7-Zip C++ कोर (`26.06`) पर आधारित macOS के लिए एक नेटिव आर्काइव मैनेजर और क्लासिक डुअल-पैनल फ़ाइल ब्राउज़र।**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [粵語（廣東話）](README.yue.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md) · [العربية](README.ar.md)<br />
[বাংলা](README.bn.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [اردو](README.ur.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md)

![Platform](https://img.shields.io/badge/macOS-14.0%2B-blue)
![Architecture](https://img.shields.io/badge/Architecture-Universal%20(Apple%20Silicon%20%2B%20Intel)-black)
![7-Zip Core](https://img.shields.io/badge/7--Zip%20Core-26.06-brightgreen)
![Languages](https://img.shields.io/badge/Languages-95-orange)

</div>

---

## परिचय

**D7-ZIP Classical**, Windows के प्रसिद्ध **7-Zip File Manager** की गति और क्लासिक दो-पैनल लेआउट को macOS पर एक हल्के, नेटिव SwiftUI + AppKit ऐप के रूप में लाता है, जो सीधे आधिकारिक **7-Zip 26.06** C++ इंजन द्वारा संचालित है।

## D7-ZIP Classical क्यों चुनें? (Windows बिल्ट-इन एक्सट्रैक्टर के साथ 100% संगत)

> [!TIP]
> **Windows में macOS ZIP फ़ाइलों के न खुलने की समस्या का पूरा समाधान**
> अक्सर देखा गया है कि macOS के बिल्ट-इन आर्काइव यूटिलिटी से बनी `.zip` फ़ाइलें Windows 10/11 के डिफ़ॉल्ट "Extract All" में एरर देती हैं, फ़ाइलनाम बिगड़ जाते हैं, या `__MACOSX` और `._*` जैसी अनावश्यक फ़ाइलें भर जाती हैं।
>
> **D7-ZIP Classical को Windows की पूर्ण संगतता के लिए विशेष रूप से ऑप्टिमाइज़ और टेस्ट किया गया है:**
> - आधिकारिक **7-Zip 26.06** कोर के साथ **UTF-8 फ़ाइलनाम फ़्लैग (`-mcu=on`, PKZIP Bit 11)** और मानक **Deflate** का उपयोग कर `.zip` पैक करता है।
> - डिफ़ॉल्ट रूप से **`__MACOSX`**, **`.DS_Store`** और **`._*`** मेटाडेटा को अपने आप बाहर रखता है।
> - AES-256 के साथ **ZipCrypto (Windows Compatible)** एन्क्रिप्शन को सपोर्ट करता है — Windows के बिल्ट-इन एक्सट्रैक्टर पर बिना किसी त्रुटि के परीक्षण किया गया।

## स्क्रीनशॉट

<table>
  <tr>
    <td width="58%" align="center">
      <img src="file-manager.png" alt="डुअल-पैनल फ़ाइल मैनेजर" /><br />
      <sub><b>क्लासिक 2-पैनल मोड (F9)</b></sub>
    </td>
    <td width="42%" align="center">
      <img src="add-to-archive.png" alt="आर्काइव में जोड़ें संवाद" /><br />
      <sub><b>आर्काइव निर्माण विकल्प</b></sub>
    </td>
  </tr>
</table>

## मुख्य विशेषताएँ

- **आधिकारिक 7-Zip 26.06 यूनिवर्सल कोर (`arm64` + `x86_64`)**: बिना किसी बाहरी CLI निर्भरता के स्टैटिक रूप से शामिल।
- **क्लासिक 7-Zip UI**: सिंगल या **2-पैनल (`F9`)**, `F2`–`F7` शॉर्टकट, Quick Look (`F3`), प्रॉपर्टीज़ (`Cmd+I`), और **Test Archive** अखंडता जाँच।
- **Finder राइट-क्लिक एक्सटेंशन**: Finder में सीधे **Open Archive**, **Extract Here**, **Extract Files...**, **Add to Archive...**, **Test Archive**, **RAR से 7z/ZIP रूपांतरण**, और **CRC/SHA चेकसम** — मुख्य विंडो खोले बिना त्वरित काम।
- **समर्थित फ़ॉर्मैट**: बनाना: `7z`, `zip`, `tar`, `gzip`, `bzip2`, `xz`; खोलना/निकालना: `7z`, `zip`, `rar` / `rar5`, `tar`, `gz`, `bz2`, `xz`, `tgz`, `cab`, `iso`, `.001` आदि।
- **अंतर्निहित टूल्स**: CPU बेंचमार्क, फ़ाइल स्प्लिट/कम्बाइन, चेकसम कैलकुलेटर, फ़ाइल एसोसिएशन और **वैकल्पिक अपडेट जाँच** (सेटिंग्स में बंद/चालू किया जा सकता है)।
- **95 भाषाओं का सपोर्ट** (आधिकारिक 7-Zip भाषा पैक सहित)।

## सिस्टम आवश्यकताएँ और इंस्टॉलेशन

- **macOS 14.0 (Sonoma)** या नया (`Apple Silicon` / `Intel`)।
- [GitHub Releases](https://github.com/vicrtang/D7-ZIP-Classical/releases) से `D7-ZIP-Classical.dmg` डाउनलोड करें और **D7Z.app** को **Applications** में ड्रैग करें।
- पहली बार खोलने पर (यदि Apple Notarized नहीं है): **System Settings → Privacy & Security → Open Anyway** चुनें या टर्मिनल में `xattr -cr /Applications/D7Z.app` चलाएँ, और Extensions में **D7ZFinderExtension** सक्षम करें।

## लाइसेंस

- **7-Zip Core**: Copyright © 1999–2026 Igor Pavlov ([github.com/ip7z/7zip](https://github.com/ip7z/7zip)), **GNU LGPL v2.1+** के अंतर्गत (`Rar*` पर unRAR प्रतिबंध और LZFSE/ZSTD/XXH64 पर BSD लाइसेंस लागू)। देखें [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt) और [7-Zip License](https://www.7-zip.org/license.txt)।
