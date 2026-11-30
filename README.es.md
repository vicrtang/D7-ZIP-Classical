<div align="center">

<img src="appicon-256.png" width="96" height="96" alt="D7-ZIP Classical Icon" />

# D7-ZIP Classical

**Un gestor de archivos comprimidos nativo para macOS con panel doble clásico, basado directamente en el núcleo C++ oficial de 7-Zip (`26.06`) de Igor Pavlov.**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [粵語（廣東話）](README.yue.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md) · [العربية](README.ar.md)<br />
[বাংলা](README.bn.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [اردو](README.ur.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md)

![Platform](https://img.shields.io/badge/macOS-14.0%2B-blue)
![Architecture](https://img.shields.io/badge/Arquitectura-Universal%20(Apple%20Silicon%20%2B%20Intel)-black)
![7-Zip Core](https://img.shields.io/badge/N%C3%BAcleo%207--Zip-26.06-brightgreen)
![Languages](https://img.shields.io/badge/Idiomas-95-orange)

</div>

---

## Descripción general

**D7-ZIP Classical** traslada a macOS la fluidez y el clásico diseño de **7-Zip File Manager** de Windows como una aplicación nativa en SwiftUI + AppKit impulsada directamente por el motor C++ oficial **7-Zip 26.06**.

Tanto si necesitas gestionar archivos comprimidos en vista de doble panel (`F9`), comprimir o extraer al instante desde el menú contextual del Finder sin abrir la ventana principal, como crear archivos `.zip` y `.7z` totalmente compatibles con Windows sin errores ni caracteres corruptos, D7-ZIP Classical combina lo mejor de ambos mundos.

## ¿Por qué D7-ZIP Classical? (100% compatible con el extractor integrado de Windows)

> [!TIP]
> **Soluciona el fallo de los archivos ZIP de macOS en el extractor nativo de Windows**
> Numerosos usuarios reportan que los archivos `.zip` creados con la Utilidad de Compresión integrada de macOS fallan al extraerse con «Extraer todo» del Explorador de Windows 10/11, o muestran nombres corruptos y carpetas basura como `__MACOSX` y `._*`.
>
> **D7-ZIP Classical está optimizado y probado para garantizar compatibilidad total con Windows:**
> - Empaqueta `.zip` mediante el motor oficial **7-Zip 26.06** aplicando estrictamente la bandera **UTF-8 (`-mcu=on`, bit 11 de PKZIP)** y **Deflate** estándar.
> - Excluye por defecto los metadatos ocultos de Apple (**`__MACOSX`**, **`.DS_Store`**, **`._*`**).
> - Soporta cifrado **ZipCrypto (compatible con Windows)** junto a AES-256, verificado para descomprimir sin errores ni nombres dañados directamente con el extractor integrado de Windows.

## Capturas de pantalla

<table>
  <tr>
    <td width="58%" align="center">
      <img src="file-manager.png" alt="Gestor de archivos en doble panel" /><br />
      <sub><b>Gestor en doble panel (F9)</b></sub>
    </td>
    <td width="42%" align="center">
      <img src="add-to-archive.png" alt="Diálogo Añadir al archivo" /><br />
      <sub><b>Opciones de compresión</b></sub>
    </td>
  </tr>
</table>

## Características principales

- **Núcleo oficial 7-Zip 26.06 (`arm64` + `x86_64`)**: Integrado de forma estática como binario Universal sin dependencias externas.
- **Interfaz clásica de 7-Zip File Manager**:
  - Vista simple o **doble panel (`F9`)** con atajos clásicos: Renombrar (`F2`), Vista rápida (`F3`), Editar (`F4`), Copiar (`F5`), Mover (`F6`), Nueva carpeta (`F7`), Propiedades (`Cmd+I`) e Historial de carpetas.
  - Navegación dentro de archivos comprimidos, adición, actualización, eliminación, comentarios y **comprobación de integridad (Test Archive)**.
- **Extensión de Finder y Servicios de macOS**:
  - Acciones directas desde el clic derecho en Finder: **Abrir archivo**, **Extraer aquí**, **Extraer ficheros...**, **Extraer en `"<Archive>/"`**, **Añadir al archivo...**, **Comprobar archivo**, **Convertir RAR a 7z/ZIP...** y **Sumas CRC/SHA**.
  - Las acciones rápidas se ejecutan en una ventana compacta independiente sin abrir el gestor completo.
- **Formatos soportados**:
  - **Creación**: `7z`, `zip`, `tar`, `gzip`, `bzip2`, `xz` (LZMA2, LZMA, PPMd, BZip2, Deflate, Deflate64, Copy, AES-256 / ZipCrypto, cifrado de nombres, bloques sólidos, multihilo y volúmenes divididos).
  - **Apertura y extracción**: `7z`, `zip`, `rar` / `rar5`, `tar`, `gz`, `bz2`, `xz`, `tgz`, `cab`, `iso`, volúmenes `.001` y más.
- **Herramientas integradas**:
  - **Banco de pruebas de CPU (Benchmark)**, **Dividir / Combinar archivos (`.001`)**, **Calculadora CRC32/CRC64/SHA-1/SHA-256**, **Asociaciones de archivos** y **Comprobación opcional de actualizaciones** en GitHub Releases (desactivable en **Ajustes → General e interfaz**).
- **95 idiomas de interfaz** importados y adaptados a partir de los paquetes oficiales de 7-Zip.

## Requisitos del sistema

- **macOS 14.0 (Sonoma)** o superior (`Apple Silicon` o `Intel`)

## Instalación (DMG)

1. Descarga el último `D7-ZIP-Classical.dmg` desde [GitHub Releases](https://github.com/vicrtang/D7-ZIP-Classical/releases).
2. Abre el `.dmg` y arrastra **D7Z.app** a **Aplicaciones**.
3. **Primer inicio (versión sin notarización de Apple)**:
   - Abre **D7Z.app** una vez, cierra el aviso y ve a **Ajustes del Sistema → Privacidad y seguridad → Abrir de todos modos**, o ejecuta en Terminal:
     ```bash
     xattr -cr /Applications/D7Z.app
     ```
4. Activa **D7ZFinderExtension** en **Ajustes del Sistema → Privacidad y seguridad → Extensiones**.

## Atajos de teclado

| Atajo | Acción |
| :--- | :--- |
| `F2` / `F3` / `F4` | Renombrar / Vista rápida / Editar |
| `F5` / `F6` / `F7` | Copiar a... / Mover a... / Nueva carpeta |
| `F9` / `Tab` | Alternar 2 paneles / Cambiar panel activo |
| `Backspace` / `Cmd+↑` | Subir un nivel |
| `Cmd+R` / `Cmd+I` / `Cmd+,` | Actualizar / Propiedades / Ajustes |

## Licencia y agradecimientos

- **Núcleo 7-Zip**: Copyright © 1999–2026 Igor Pavlov ([github.com/ip7z/7zip](https://github.com/ip7z/7zip)), bajo licencia **GNU LGPL v2.1+** (con restricción unRAR en `Rar*` y BSD en módulos LZFSE/ZSTD/XXH64). Ver [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt) y [7-Zip License](https://www.7-zip.org/license.txt).
