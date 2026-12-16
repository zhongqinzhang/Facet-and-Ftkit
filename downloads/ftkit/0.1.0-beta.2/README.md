**English** | [简体中文](README.zh-CN.md)

# Ftkit 0.1.0-beta.2 · Linux x86_64

**[Download the archive · 6.82 MB](https://github.com/zhongqinzhang/Facet-and-Ftkit/releases/download/ftkit-v0.1.0-beta.2/ftkit-0.1.0-beta.2-linux-x86_64.tar.gz)** · [Repository copy](ftkit-0.1.0-beta.2-linux-x86_64.tar.gz?raw=true) · [SHA-256](https://github.com/zhongqinzhang/Facet-and-Ftkit/releases/download/ftkit-v0.1.0-beta.2/SHA256SUMS.txt)

[User guide](user-guide.txt) · [User guide in Chinese](用户手册.txt) · [Release history in Chinese](更新说明.txt) · [Build information](BUILDINFO.json)

## Contents

1. [Installing and upgrading](#install)
2. [Changes since the October preview](#changes)
3. [Verification and limitations](#verify)

<a id="install"></a>
## Installing and upgrading

Beta 2 follows the October 22 preview even though its version number is lower. It adopts the version number of [Facet Beta 2](../../facet/0.1.0-beta.2/README.md).

Download the archive and SHA256SUMS.txt into the same directory, then run the following commands in Bash. Extract to a new directory when upgrading.

~~~bash
sha256sum -c SHA256SUMS.txt
tar -xzf ftkit-0.1.0-beta.2-linux-x86_64.tar.gz
cd ftkit-0.1.0-beta.2-linux-x86_64
bash verify.sh
source "$HOME/.config/ftkit/env.sh"
ftkit --version
~~~

The final command should print `ftkit 0.1.0-beta.2`. The verification script runs sample conversions and adds the extracted directory to your Bash path. Keep the directory in place. To verify without changing your shell configuration, run `bash verify.sh --no-install` instead. Start `ftkit` in the calculation directory and choose a task number.

<a id="changes"></a>
## Changes since the October preview

- Use 401 for a scalar Cube file, 402 for Quantum ESPRESSO XML with DAT or HDF5, and 403 for ABACUS density data. For example, `ftkit -task 402 -i Si.save --field total -o density.cube` produces a Cube file you can open in Facet.
- Task 101 can sample a trajectory with `--stride N`. Task 103 handles NEB coordinate scaling more reliably. The October phonon heading fix remains included.
- Large trajectories use temporary disk space. Choose a new output path with `-o` to preserve previous results.

<a id="verify"></a>
## Verification and limitations

The Linux executable is statically linked and includes HDF5. Running it requires neither Python nor a separate QE installation. The verification script uses Bash 4+, coreutils, awk, grep and cmp.

On the Windows build host, 63 Rust tests passed. The one external VASP 6.5.1 phonon test usually skipped by the suite also passed in a separate run. Four packaging tests and five Git Bash installation tests passed. The archive passed the ELF audit and all 260 file checksums. Execution on a Linux host and compatibility with old kernels remain unverified. QE density tests use synthetic reference inputs.

[Checksum file](SHA256SUMS.txt) · [Latest downloads](../../../README.md#downloads)
