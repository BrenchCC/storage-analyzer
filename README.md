# Storage Analyzer

Storage Analyzer 是一个面向 macOS、Windows 和 Linux 的磁盘空间分析 Skill。它扫描常见的大目录，由 AI 助手判断哪些内容可以重新生成、哪些需要自己筛选，再生成一份可在浏览器中查看的 HTML 报告。

报告列出磁盘容量、占用前五的项目、预计可释放的空间和建议处理顺序。例如，同样占用 10 GB，构建缓存通常可以重新生成，离线视频需要先确认是否还要保留，应用数据库则应通过应用自身管理。

**扫描只读取目录和文件元数据。** 查看报告不会自动清理文件。需要清理时，可以在本地服务模式下逐项确认。

## 快速开始

准备好 Python 3 和一个能读取本地文件、执行命令的 AI 助手。脚本只使用 Python 标准库，无需安装第三方 Python 包。

在助手中打开本仓库，发送以下请求即可体验完整流程。

> 请按照 [SKILL.md](SKILL.md) 分析这台电脑的磁盘占用。列出占用最大的五项，说明哪些可以清理、预计能释放多少空间。生成静态 HTML 报告，不要删除或移动任何文件。

如果已将整个仓库放入助手的 Skills 目录，并且助手已加载 `storage-analyzer`，也可以直接发送以下请求。

> 用 storage-analyzer 看看磁盘空间都用在哪了。打开本地交互报告，我来逐项确认要清理的内容。

## 如何阅读报告

先看磁盘总览和占用排行，再按建议顺序查看分级清单。**占用大并不意味着可以删除。** 分级清单只列出需要做清理决定的项目。

| 分级 | 常见内容 | 本地报告中的操作 |
| --- | --- | --- |
| 🟢 可自动清理 | 已核实可再生的构建缓存、临时文件 | 移到回收站或直接删除 |
| 🟡 需人工判断 | 离线视频、下载文件、聊天记录 | 打开目录检查。仅已核实的子路径可移到回收站 |
| 🔴 谨慎清理 | 大型应用、应用核心数据 | 查看卸载或迁移建议。提供应用路径时可定位应用，无删除按钮 |

扫描按目录分组，父目录可能已包含子目录的占用量。例如，主目录统计通常已包含下载目录，不能把两者直接相加。硬链接、文件压缩和回收站保留也会影响实际释放量。

## 分步运行

以下命令均从仓库根目录执行，假设 `python` 指向 Python 3。

### 1. 扫描磁盘

macOS 和 Linux 在终端执行以下命令。

```bash
python scripts/scan.py > storage_scan.json
```

Windows 在 PowerShell 中显式指定 UTF-8 编码。

```powershell
python scripts/scan.py | Out-File -Encoding utf8 storage_scan.json
```

脚本自动识别系统，统计磁盘容量和常见目录的占用。各平台的扫描范围和清理建议见下表。

| 平台 | 重点目录 | 系统工具 |
| --- | --- | --- |
| [macOS](references/macos.md) | 用户资源库、应用容器、应用程序、下载目录、开发缓存 | 使用 `du`、`diskutil`，移到废纸篓时使用 `osascript` |
| [Windows](references/windows.md) | 用户目录、AppData、临时目录、Program Files、开发缓存 | 使用 Python 遍历目录，通过 Windows 系统接口移到回收站 |
| [Linux](references/linux.md) | 主目录、`~/.cache`、`~/.local/share`、`/var`、`/tmp` | 统计使用 `du` 和 GNU `df`，桌面操作需要 `xdg-open` 和 `gio` 或 `trash` |

### 2. 生成分级建议

**扫描结果 `storage_scan.json` 和报告输入 `storage_analysis.json` 是两个不同的文件。** 扫描脚本只统计占用，报告脚本只负责展示。两者之间的内容识别和风险分级由 AI 助手完成。

已有扫描结果时，可以直接把这段请求交给助手。

> 请按 SKILL.md 的分析和分级规则读取 storage_scan.json，结合对应系统的参考文档核实大目录的用途。保留完整的 system 对象，说明未能读取或跳过的目录，按 scripts/build_report.py 顶部的字段说明生成 UTF-8 编码的 storage_analysis.json。只做分析，不执行清理。

也可以参照[报告输入格式](scripts/build_report.py)手动整理。展示路径写入 `path`，允许清理的具体绝对路径写入 `trash_paths`。无法确认用途的目录应留给用户检查。

### 3. 选择报告模式

**静态报告**适合留存或复查。运行后用浏览器打开 `storage-report.html`，页面没有删除按钮。

```bash
python scripts/build_report.py storage_analysis.json storage-report.html
```

**本地服务**适合边查看边处理。运行后会自动打开浏览器，服务仅监听 `127.0.0.1` 的随机端口。按 `Ctrl+C` 可停止服务，连续 30 分钟没有请求也会自动退出。

```bash
python scripts/server.py storage_analysis.json
```

服务根据分析文件中的路径和分级决定可用操作。若看不到清理按钮，先确认打开的是本地服务地址，再检查对应项目的分级和 `trash_paths`。

## 清理与隐私

- 仅使用来源可信、路径已核实的分析文件启动服务。确认操作前，检查目标路径并关闭相关应用。
- 移到回收站后，文件通常仍占用磁盘空间。**直接删除会绕过回收站，无法通过回收站恢复。**
- 扫描结果、分析文件和 HTML 报告可能包含用户名、本机路径和应用信息。提交到仓库或分享前请检查并脱敏。

## 许可证

本项目采用 [MIT 许可证](LICENSE)。
