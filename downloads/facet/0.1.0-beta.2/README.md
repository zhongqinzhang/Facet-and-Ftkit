**English** | [简体中文](README.zh-CN.md)

# Facet 0.1.0-beta.2 · Windows x64

**[Download the bilingual installer · 13.49 MB](https://github.com/zhongqinzhang/Facet-and-Ftkit/releases/download/facet-v0.1.0-beta.2/Facet-Setup-0.1.0-beta.2-x64.exe)** · [Repository copy](Facet-Setup-0.1.0-beta.2-x64.exe?raw=true) · [SHA-256](SHA256SUMS.txt)

[User guide](docs/en-US/user-guide.txt) · [Release notes](docs/en-US/release-notes.txt) · [Website](https://g.ruc.edu.cn/fct/)

## Contents

1. [Installing Beta 2](#install)
2. [Updates and verification](#verify)
3. [Third-party notices](#licenses)

<a id="install"></a>
## Installing Beta 2

Save your work, close Facet and run the EXE. Choose English or Simplified Chinese and follow the setup prompts. If you use Beta 1, run this installer once to enable in-app updates. The version shown in **Help → About Facet** should be `0.1.0-beta.2`.

<a id="verify"></a>
## Updates and verification

Choose **Check for updates** in About. When an update is available, Facet downloads it from the website, verifies the update signature and lets you save your project before installation. The application reopens after a successful update.

The EXE and the [MSI](https://github.com/zhongqinzhang/Facet-and-Ftkit/releases/download/facet-v0.1.0-beta.2/Facet-0.1.0-beta.2-x64.msi) are from the December 11 website build. The EXE is the normal installation route. The MSI, [detached signature](Facet-0.1.0-beta.2-x64.msi.sig) and [website manifest](latest.json) are provided for the updater and for verification. Windows Installer uses the internal version `0.1.1`.

The four files matched the website byte for byte on December 16, 2026. The updater signature on the MSI was verified with the client public key. The installer was not run again for this mirror. [Manifest and file hashes](release-manifest.json).

~~~powershell
Get-FileHash -Algorithm SHA256 .\Facet-Setup-0.1.0-beta.2-x64.exe
~~~

Expected SHA-256 for the EXE

`3627c6c1528768598f7d5c210d128b727f970db6d99616dcab646f5824da5a63`

<a id="licenses"></a>
## Third-party notices

[Notices](licenses/README.md) · [Corresponding third-party source](third-party-sources/README.md) · [Latest downloads](../../../README.md#downloads)
