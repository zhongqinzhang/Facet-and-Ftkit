[English](README.md) | **简体中文**

# Facet 0.1.0-beta.2 · Windows x64

**[下载双语安装包 · 13.49 MB](https://github.com/zhongqinzhang/Facet-and-Ftkit/releases/download/facet-v0.1.0-beta.2/Facet-Setup-0.1.0-beta.2-x64.exe)** · [仓库备用下载](Facet-Setup-0.1.0-beta.2-x64.exe?raw=true) · [SHA-256](SHA256SUMS.txt)

[使用手册](docs/zh-CN/user-guide.txt) · [更新说明](docs/zh-CN/release-notes.txt) · [官网](https://g.ruc.edu.cn/fct/)

## 目录

1. [安装 Beta 2](#install)
2. [检查更新与校验](#verify)
3. [第三方许可](#licenses)

<a id="install"></a>
## 安装 Beta 2

保存工作并关闭 Facet，运行 EXE，选择简体中文或 English，再按提示完成安装。使用 Beta 1 的用户需要先运行一次本安装包，之后即可在软件内更新。打开“帮助 → 关于 Facet”，核对版本号为 `0.1.0-beta.2`。

<a id="verify"></a>
## 检查更新与校验

在“关于 Facet”中选择“检查更新”。发现新版本后，程序会从官网下载更新文件，验证签名并在安装前提供保存项目的选项。安装成功后自动重新打开 Facet。

本页使用 2026 年 12 月 11 日的官网原包。日常安装请选择 EXE。[MSI](https://github.com/zhongqinzhang/Facet-and-Ftkit/releases/download/facet-v0.1.0-beta.2/Facet-0.1.0-beta.2-x64.msi)、[更新签名](Facet-0.1.0-beta.2-x64.msi.sig)和[官网清单副本](latest.json)供应用更新与核验使用。Windows Installer 内部版本为 `0.1.1`。

2026 年 12 月 16 日已逐一核对这四个文件与官网的 SHA-256，并使用客户端公钥验证 MSI 更新签名。本次同步未重新运行安装程序。详见[发行清单](release-manifest.json)。

~~~powershell
Get-FileHash -Algorithm SHA256 .\Facet-Setup-0.1.0-beta.2-x64.exe
~~~

EXE 的 SHA-256 应为

`3627c6c1528768598f7d5c210d128b727f970db6d99616dcab646f5824da5a63`

<a id="licenses"></a>
## 第三方许可

[许可声明](licenses/README.zh-CN.md) · [第三方对应源码](third-party-sources/README.zh-CN.md) · [返回最新下载](../../../README.zh-CN.md#downloads)
