[English](README.md) | **简体中文**

# 第三方对应源码

## 目录

1. [归档内容](#archives)
2. [核对与分发](#verification)

<a id="archives"></a>
## 归档内容

这些归档用于提供第三方许可材料，不含 Facet 自有源码，也不需要安装。

| 归档 | 对应组件 |
| --- | --- |
| [WiX 3.14.1 源码](wix3-b40e9a32c24033e11b77baf2c91a704382f898ed.zip) | 固定 b40e9a32 完整未修改源码，含 MSI 内嵌 UI 动作、辅助库、图像、构建文件。LICENSE.TXT 为 MS-RL。 |
| [option-ext 0.2.0](option-ext-0.2.0.crate) | 保守依赖清单保留的 MPL-2.0 原始 crate；Windows 消费路径未使用该代码。.crate 是 tar.gz 归档。 |

<a id="verification"></a>
## 核对与分发

[SOURCE-MANIFEST.json](SOURCE-MANIFEST.json) 记录来源和文件大小。[SHA256SUMS.txt](SHA256SUMS.txt) 列出两份归档的校验值。已核对本版的第三方组件版本和归档摘要。再次分发时，请一并提供这些文件和许可声明。

[版本说明](../README.zh-CN.md) · [许可目录](../licenses/README.zh-CN.md)
