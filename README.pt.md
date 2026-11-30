<div align="center">

<img src="appicon-256.png" width="96" height="96" alt="Ícone do D7-ZIP Classical" />

# D7-ZIP Classical

**Um gerenciador de arquivos compactados nativo para macOS com painel duplo clássico, construído diretamente sobre o núcleo C++ oficial do 7-Zip (`26.06`) de Igor Pavlov.**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [粵語（廣東話）](README.yue.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md) · [العربية](README.ar.md)<br />
[বাংলা](README.bn.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [اردو](README.ur.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md)

![Platform](https://img.shields.io/badge/macOS-14.0%2B-blue)
![Architecture](https://img.shields.io/badge/Arquitetura-Universal%20(Apple%20Silicon%20%2B%20Intel)-black)
![7-Zip Core](https://img.shields.io/badge/N%C3%BAcleo%207--Zip-26.06-brightgreen)
![Languages](https://img.shields.io/badge/Idiomas-95-orange)

</div>

---

## Visão Geral

**D7-ZIP Classical** traz a eficiência e o layout clássico de dois painéis do **7-Zip File Manager** do Windows para o macOS em um aplicativo nativo em SwiftUI + AppKit alimentado diretamente pelo motor C++ oficial **7-Zip 26.06**.

## Por que escolher o D7-ZIP Classical? (100% compatível com o extrator nativo do Windows)

> [!TIP]
> **Resolve falhas de arquivos ZIP do macOS no extrator integrado do Windows**
> Muitos usuários relatam que arquivos `.zip` gerados pelo utilitário nativo do macOS falham ao serem extraídos pelo "Extrair Tudo" do Windows 10/11, corrompem acentos/caracteres ou criam pastas indesejadas como `__MACOSX` e `._*`.
>
> **O D7-ZIP Classical foi otimizado e testado para compatibilidade total no Windows:**
> - Empacota `.zip` pelo motor oficial **7-Zip 26.06** com flag estrita de **UTF-8 (`-mcu=on`, PKZIP Bit 11)** e **Deflate** padrão.
> - Remove automaticamente **`__MACOSX`**, **`.DS_Store`** e **`._*`** por padrão.
> - Suporta criptografia **ZipCrypto (compatível com Windows)** além de AES-256, testado com extração limpa no Explorador de Arquivos do Windows.

## Capturas de Tela

<table>
  <tr>
    <td width="58%" align="center">
      <img src="file-manager.png" alt="Gerenciador em painel duplo" /><br />
      <sub><b>Gerenciador em painel duplo (F9)</b></sub>
    </td>
    <td width="42%" align="center">
      <img src="add-to-archive.png" alt="Adicionar ao arquivo" /><br />
      <sub><b>Opções de compactação</b></sub>
    </td>
  </tr>
</table>

## Recursos Principais

- **Núcleo oficial 7-Zip 26.06 Universal (`arm64` + `x86_64`)** embutido estaticamente.
- **Interface clássica do 7-Zip**: Painel único ou **2 painéis (`F9`)**, atalhos `F2`–`F7`, Visualização Rápida (`F3`), Propriedades (`Cmd+I`), edição e teste de integridade (**Test Archive**).
- **Extensão de Menu de Contexto no Finder**: Botão direito direto no Finder (**Abrir arquivo**, **Extrair aqui**, **Extrair arquivos...**, **Adicionar ao arquivo...**, **Testar arquivo**, **Converter RAR para 7z/ZIP...**, **CRC/SHA**) em janela compacta dedicada sem abrir a janela principal desnecessariamente.
- **Formatos suportados**: Criação em `7z`, `zip`, `tar`, `gzip`, `bzip2`, `xz`; extração de `7z`, `zip`, `rar` / `rar5`, `tar`, `gz`, `bz2`, `xz`, `tgz`, `cab`, `iso`, `.001` e mais.
- **Utilitários integrados**: Benchmark de CPU, Dividir/Combinar arquivos, Checksums, Associação de arquivos e **Verificação opcional de atualizações** no GitHub Releases (desativável nos Ajustes).
- **95 idiomas de interface** baseados nos pacotes oficiais do 7-Zip.

## Requisitos e Instalação

- **macOS 14.0 (Sonoma)** ou posterior (`Apple Silicon` / `Intel`).
- Baixe `D7-ZIP-Classical.dmg` em [GitHub Releases](https://github.com/vicrtang/D7-ZIP-Classical/releases) e arraste **D7Z.app** para **Aplicativos**.
- Na primeira abertura (build sem notarização Apple), use **Abrir Mesmo Assim** em **Ajustes do Sistema → Privacidade e Segurança** ou execute `xattr -cr /Applications/D7Z.app`, e ative **D7ZFinderExtension** em **Extensões**.

## Licença e Créditos

- **Núcleo 7-Zip**: Copyright © 1999–2026 Igor Pavlov ([github.com/ip7z/7zip](https://github.com/ip7z/7zip)), sob **GNU LGPL v2.1+** (com restrição unRAR em `Rar*` e BSD em LZFSE/ZSTD/XXH64). Consulte [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt) e [7-Zip License](https://www.7-zip.org/license.txt).
