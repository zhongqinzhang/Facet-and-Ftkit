[English](README.md) | **简体中文**

# Facet & Ftkit

<a id="downloads"></a>
## 最新下载

| 软件 | 版本 | 平台 | 下载 |
| --- | --- | --- | --- |
| **Facet** | **0.1.0-beta.2** | Windows x64 · 中英双语 | **[下载安装包 · 13.49 MB](https://github.com/zhongqinzhang/Facet-and-Ftkit/releases/download/facet-v0.1.0-beta.2/Facet-Setup-0.1.0-beta.2-x64.exe)** · [仓库备用](https://raw.githubusercontent.com/zhongqinzhang/Facet-and-Ftkit/main/downloads/facet/0.1.0-beta.2/Facet-Setup-0.1.0-beta.2-x64.exe) |
| **Ftkit** | **0.1.0-beta.2** | Linux x86_64 | **[下载压缩包 · 6.82 MB](https://github.com/zhongqinzhang/Facet-and-Ftkit/releases/download/ftkit-v0.1.0-beta.2/ftkit-0.1.0-beta.2-linux-x86_64.tar.gz)** · [仓库备用](https://raw.githubusercontent.com/zhongqinzhang/Facet-and-Ftkit/main/downloads/ftkit/0.1.0-beta.2/ftkit-0.1.0-beta.2-linux-x86_64.tar.gz) |

**使用手册** · [Facet 中文手册](downloads/facet/0.1.0-beta.2/docs/zh-CN/user-guide.txt) · [Ftkit 中文手册](downloads/ftkit/0.1.0-beta.2/用户手册.txt)

**安装说明** · [Facet](downloads/facet/0.1.0-beta.2/README.zh-CN.md) · [Ftkit](downloads/ftkit/0.1.0-beta.2/README.zh-CN.md)

[历史版本](downloads/README.zh-CN.md) · [更新记录](CHANGELOG.zh-CN.md) · [版本清单](versions.json) · [官网](https://g.ruc.edu.cn/fct/)

Facet 用于晶体、原子结构和计算结果可视化。Ftkit 将 VASP、Quantum ESPRESSO、ABACUS 计算结果及单标量 Cube 文件转换成 Facet 可以读取的文件。由中国人民大学 [Ji Group](https://g.ruc.edu.cn/) 开发。

## 目录

1. [最新下载](#downloads)
2. [开始使用](#quick-start)
3. [Beta 2 的变化](#changes)
4. [校验与版本管理](#versions)
5. [反馈](#feedback)

<a id="quick-start"></a>
## 开始使用

- **Facet** · 保存工作，关闭 Facet，运行 EXE 并选择安装语言。Beta 1 用户先安装一次 Beta 2，之后可在软件内更新。
- **Ftkit** · [校验并解压](downloads/ftkit/0.1.0-beta.2/README.zh-CN.md#install)，依次运行 `bash verify.sh` 和 `source "$HOME/.config/ftkit/env.sh"`，并保留解压目录。用 `ftkit --version` 核对版本，然后进入计算目录运行 `ftkit`。

<a id="changes"></a>
## Beta 2 的变化

**Facet** 支持从“帮助 → 关于 Facet → 检查更新”下载并验证官网更新。这里提供 2026 年 12 月 11 日的官网原包。[更新说明](downloads/facet/0.1.0-beta.2/docs/zh-CN/release-notes.txt)

**Ftkit** 从本版开始与 Facet 统一版本号。Beta 2 接替 10 月 22 日的 `0.1.3-preview-20261022-phononfix`，增加密度转换任务 401–403 和轨迹抽帧，修复 NEB 缩放问题。Linux 程序已完成交叉编译与静态链接检查，尚未在 Linux 实机运行。[变化与验证范围](downloads/ftkit/0.1.0-beta.2/README.zh-CN.md#changes)

<a id="versions"></a>
## 校验与版本管理

[Facet SHA-256](downloads/facet/0.1.0-beta.2/SHA256SUMS.txt) · [Ftkit SHA-256](downloads/ftkit/0.1.0-beta.2/SHA256SUMS.txt)

每个发行包使用独立目录和标签。[versions.json](versions.json) 指定每个产品的当前版本。旧版本的文件、手册和校验值继续保留。

安装请使用上面的 EXE 或 tar.gz。GitHub 自动生成的源码归档是本发行仓库的快照。仓库不含两个应用的自有源码。[Facet 许可声明](downloads/facet/0.1.0-beta.2/licenses/README.zh-CN.md)和[对应第三方源码](downloads/facet/0.1.0-beta.2/third-party-sources/README.zh-CN.md)随安装包提供，Ftkit 的许可声明在压缩包内。

<a id="feedback"></a>
## 反馈

请在 [Issues](https://github.com/zhongqinzhang/Facet-and-Ftkit/issues) 中注明产品名、完整版本、操作系统和复现步骤。
