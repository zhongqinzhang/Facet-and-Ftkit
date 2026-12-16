[English](README.md) | **简体中文**

# Ftkit 0.1.0-beta.2 · Linux x86_64

**[下载压缩包 · 6.82 MB](https://github.com/zhongqinzhang/Facet-and-Ftkit/releases/download/ftkit-v0.1.0-beta.2/ftkit-0.1.0-beta.2-linux-x86_64.tar.gz)** · [仓库备用下载](ftkit-0.1.0-beta.2-linux-x86_64.tar.gz?raw=true) · [下载校验文件](https://github.com/zhongqinzhang/Facet-and-Ftkit/releases/download/ftkit-v0.1.0-beta.2/SHA256SUMS.txt)

[中文使用手册](用户手册.txt) · [更新说明](更新说明.txt) · [构建摘要](BUILDINFO.json)

## 目录

1. [安装与升级](#install)
2. [相比十月预览包的变化](#changes)
3. [验证与限制](#verify)

<a id="install"></a>
## 安装与升级

本版发布晚于 10 月 22 日的预览包，版本号与 [Facet Beta 2](../../facet/0.1.0-beta.2/README.zh-CN.md) 对齐。请将压缩包和 SHA256SUMS.txt 放入同一目录，升级时选择新目录解压，在 Bash 中执行以下命令。

~~~bash
sha256sum -c SHA256SUMS.txt
tar -xzf ftkit-0.1.0-beta.2-linux-x86_64.tar.gz
cd ftkit-0.1.0-beta.2-linux-x86_64
bash verify.sh
source "$HOME/.config/ftkit/env.sh"
ftkit --version
~~~

最后一条应显示 `ftkit 0.1.0-beta.2`。验证脚本会执行示例转换，成功后将解压目录加入个人 Bash 配置。请保留解压目录。只做验证时，改用 `bash verify.sh --no-install`。进入计算目录，运行 `ftkit` 后按提示选择任务。

<a id="changes"></a>
## 相比十月预览包的变化

- 新增密度转换任务。401 读取单标量 Cube，402 读取 Quantum ESPRESSO 的 XML 配合 DAT 或 HDF5，403 读取 ABACUS 密度数据。例如，`ftkit -task 402 -i Si.save --field total -o density.cube` 会生成可在 Facet 中打开的 Cube 文件。
- 101 支持用 `--stride N` 对轨迹抽帧。103 修复 NEB 坐标缩放问题。保留十月版本对 VASP 声子质量修正段标题的兼容修复。
- 大轨迹会使用临时磁盘空间。默认覆盖同名输出，需要保留旧结果时请用 `-o` 指定新路径。

<a id="verify"></a>
## 验证与限制

Linux 程序静态链接并包含 HDF5，运行时无需另装 Python 或 QE。验证脚本需要 Bash 4+、coreutils、awk、grep 和 cmp。

Windows 构建机上通过 63 项 Rust 测试。工作区默认跳过的 VASP 6.5.1 真实声子用例已单独通过。另有 4 项打包测试和 5 项 Git Bash 安装测试通过。已核对 ELF 静态链接和包内全部 260 项校验值。尚未在 Linux 实机上运行，旧内核兼容性待验证。QE 密度测试使用合成样例。

[查看校验值](SHA256SUMS.txt) · [返回最新下载](../../../README.zh-CN.md#downloads)
