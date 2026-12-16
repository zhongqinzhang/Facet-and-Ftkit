**English** | [简体中文](README.zh-CN.md)

# Facet & Ftkit

<a id="downloads"></a>
## Latest downloads

| Product | Version | Platform | Download |
| --- | --- | --- | --- |
| **Facet** | **0.1.0-beta.2** | Windows x64 · English and Chinese | **[Installer · 13.49 MB](https://github.com/zhongqinzhang/Facet-and-Ftkit/releases/download/facet-v0.1.0-beta.2/Facet-Setup-0.1.0-beta.2-x64.exe)** · [Repository copy](https://raw.githubusercontent.com/zhongqinzhang/Facet-and-Ftkit/main/downloads/facet/0.1.0-beta.2/Facet-Setup-0.1.0-beta.2-x64.exe) |
| **Ftkit** | **0.1.0-beta.2** | Linux x86_64 | **[Archive · 6.82 MB](https://github.com/zhongqinzhang/Facet-and-Ftkit/releases/download/ftkit-v0.1.0-beta.2/ftkit-0.1.0-beta.2-linux-x86_64.tar.gz)** · [Repository copy](https://raw.githubusercontent.com/zhongqinzhang/Facet-and-Ftkit/main/downloads/ftkit/0.1.0-beta.2/ftkit-0.1.0-beta.2-linux-x86_64.tar.gz) |

**User manuals** · [Facet](downloads/facet/0.1.0-beta.2/docs/en-US/user-guide.txt) · [Ftkit](downloads/ftkit/0.1.0-beta.2/user-guide.txt) · [Ftkit in Chinese](downloads/ftkit/0.1.0-beta.2/用户手册.txt)

**Installation guides** · [Facet](downloads/facet/0.1.0-beta.2/README.md) · [Ftkit](downloads/ftkit/0.1.0-beta.2/README.md)

[Previous versions](downloads/README.md) · [Changelog](CHANGELOG.md) · [Version manifest](versions.json) · [Website](https://g.ruc.edu.cn/fct/)

Facet visualizes crystal structures, atomic structures and simulation results. Ftkit converts VASP, Quantum ESPRESSO and ABACUS results and scalar Cube files for use in Facet. Developed by [Ji Group](https://g.ruc.edu.cn/) at Renmin University of China.

## Contents

1. [Latest downloads](#downloads)
2. [Getting started](#quick-start)
3. [What changed in Beta 2](#changes)
4. [Checksums and versions](#versions)
5. [Feedback](#feedback)

<a id="quick-start"></a>
## Getting started

- **Facet** · Save your work, close Facet and run the EXE. Choose your installation language. If you use Beta 1, install Beta 2 once to enable future in-app updates.
- **Ftkit** · [Verify and extract the archive](downloads/ftkit/0.1.0-beta.2/README.md#install), run `bash verify.sh` and then `source "$HOME/.config/ftkit/env.sh"`. Keep the extracted directory. Run `ftkit --version` to confirm the version, then `ftkit` in a calculation directory.

<a id="changes"></a>
## What changed in Beta 2

**Facet** now downloads and verifies updates from the website through **Help → About Facet → Check for updates**. This is the original December 11, 2026 website build. [Release notes](downloads/facet/0.1.0-beta.2/docs/en-US/release-notes.txt)

**Ftkit** now uses the same version number as Facet. Beta 2 succeeds the October 22 preview `0.1.3-preview-20261022-phononfix`. It adds density conversions (401–403), trajectory sampling and NEB fixes. The Linux executable was cross-compiled and checked for static linking. Linux host testing is still pending. [Changes and verification](downloads/ftkit/0.1.0-beta.2/README.md#changes)

<a id="versions"></a>
## Checksums and versions

[Facet SHA-256](downloads/facet/0.1.0-beta.2/SHA256SUMS.txt) · [Ftkit SHA-256](downloads/ftkit/0.1.0-beta.2/SHA256SUMS.txt)

Each release has its own directory and tag. [versions.json](versions.json) identifies the current package for each product. Previous versions remain available even when the numbering changes.

Use the EXE or tar.gz above for installation. GitHub's automatic source archives are snapshots of this distribution repository. The repository contains no application source code. [Facet license notices](downloads/facet/0.1.0-beta.2/licenses/README.md) and [third-party source files](downloads/facet/0.1.0-beta.2/third-party-sources/README.md) accompany the installer. Ftkit includes its notices in the archive.

<a id="feedback"></a>
## Feedback

Include the product name, full version, operating system and steps to reproduce the problem in [Issues](https://github.com/zhongqinzhang/Facet-and-Ftkit/issues).
