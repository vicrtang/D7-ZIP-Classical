<div align="center">

<img src="appicon-256.png" width="96" height="96" alt="Icône D7-ZIP Classical" />

# D7-ZIP Classical

**Un gestionnaire d'archives natif pour macOS à double panneau classique, propulsé directement par le cœur C++ officiel 7-Zip (`26.06`) d'Igor Pavlov.**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [粵語（廣東話）](README.yue.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md) · [العربية](README.ar.md)<br />
[বাংলা](README.bn.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [اردو](README.ur.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md)

![Platform](https://img.shields.io/badge/macOS-14.0%2B-blue)
![Architecture](https://img.shields.io/badge/Architecture-Universal%20(Apple%20Silicon%20%2B%20Intel)-black)
![7-Zip Core](https://img.shields.io/badge/Moteur%207--Zip-26.06-brightgreen)
![Languages](https://img.shields.io/badge/Langues-95-orange)

</div>

---

## Présentation

**D7-ZIP Classical** apporte l'efficacité et l'interface éprouvée de **7-Zip File Manager** sous macOS grâce à une application native SwiftUI + AppKit intégrant directement le moteur C++ officiel **7-Zip 26.06**.

## Pourquoi choisir D7-ZIP Classical ? (100 % compatible avec l'extracteur Windows intégré)

> [!TIP]
> **Résout les erreurs d'extraction des fichiers ZIP macOS sous Windows**
> De nombreux utilisateurs signalent que les archives `.zip` créées par l'Utilitaire d'archive natif de macOS échouent lors de l'extraction avec l'outil intégré de Windows 10/11 (« Extraire tout »), affichent des caractères illisibles ou polluent les dossiers avec `__MACOSX` et `._*`.
>
> **D7-ZIP Classical est optimisé et testé pour une compatibilité Windows parfaite :**
> - Génère les `.zip` via **7-Zip 26.06** avec encodage **UTF-8 strict (`-mcu=on`, bit 11 PKZIP)** et compression **Deflate** standard.
> - Exclut automatiquement **`__MACOSX`**, **`.DS_Store`** et **`._*`** par défaut.
> - Prend en charge **ZipCrypto (compatible Windows)** et AES-256 ; validé sans erreur ni nom corrompu dans l'Explorateur Windows.

## Aperçu

<table>
  <tr>
    <td width="58%" align="center">
      <img src="file-manager.png" alt="Gestionnaire double panneau" /><br />
      <sub><b>Gestionnaire double panneau (F9)</b></sub>
    </td>
    <td width="42%" align="center">
      <img src="add-to-archive.png" alt="Ajouter à l'archive" /><br />
      <sub><b>Options de compression</b></sub>
    </td>
  </tr>
</table>

## Fonctionnalités clés

- **Moteur officiel 7-Zip 26.06 Universel (`arm64` + `x86_64`)** sans outil en ligne de commande externe.
- **Interface 7-Zip classique** : Mode simple ou **2 panneaux (`F9`)**, raccourcis `F2`–`F7`, Aperçu Coup d'œil (`F3`), propriétés (`Cmd+I`), test d'intégrité (**Test Archive**).
- **Extension Finder & Services macOS** : Clic droit dans le Finder (**Ouvrir l'archive**, **Extraire ici**, **Extraire les fichiers...**, **Ajouter à l'archive...**, **Contrôler l'archive**, **Convertir RAR en 7z/ZIP...**, **CRC/SHA**). Les actions rapides s'exécutent dans une fenêtre compacte dédiée sans ouvrir le gestionnaire complet.
- **Formats pris en charge** : Création `7z`, `zip`, `tar`, `gzip`, `bzip2`, `xz` ; extraction `7z`, `zip`, `rar` / `rar5`, `tar`, `gz`, `bz2`, `xz`, `tgz`, `cab`, `iso`, volumes `.001`, etc.
- **Outils intégrés** : Benchmark CPU, Découper/Combiner des fichiers, Sommes de contrôle, Associations de fichiers et **Vérification des mises à jour optionnelle** (désactivable dans **Réglages → Général et interface**).
- **95 langues d'interface** issues des packs officiels 7-Zip.

## Configuration requise & Installation

- **macOS 14.0 (Sonoma)** ou ultérieur (`Apple Silicon` / `Intel`).
- Téléchargez `D7-ZIP-Classical.dmg` depuis [GitHub Releases](https://github.com/vicrtang/D7-ZIP-Classical/releases) et glissez **D7Z.app** dans **Applications**.
- Au premier lancement (build non notarié Apple) : cliquez sur **Ouvrir quand même** dans **Réglages Système → Confidentialité et sécurité**, ou exécutez `xattr -cr /Applications/D7Z.app`, puis activez **D7ZFinderExtension** dans **Extensions**.

## Licence et remerciements

- **Moteur 7-Zip** : Copyright © 1999–2026 Igor Pavlov ([github.com/ip7z/7zip](https://github.com/ip7z/7zip)) sous licence **GNU LGPL v2.1+** (restriction unRAR sur `Rar*`, BSD sur LZFSE/ZSTD/XXH64). Voir [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt) et [7-Zip License](https://www.7-zip.org/license.txt).
