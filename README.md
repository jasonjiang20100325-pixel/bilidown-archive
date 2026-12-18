# Bilidown · Windows x64 补档

[**下载 Bilidown v2.1.1 · Windows x64**](https://github.com/jasonjiang20100325-pixel/bilidown-archive/releases/download/v2.1.1/Bilidown-v2.1.1-Windows-x64.zip)

Bilidown 是 [iuroc](https://github.com/iuroc) 开发的哔哩哔哩视频下载工具。本仓库由社区保存历史版本。感谢原作者和所有贡献者。

| 版本 | 原发行日期 | Windows x64 | 核对与查阅 |
| --- | --- | --- | --- |
| [v2.1.1](https://github.com/jasonjiang20100325-pixel/bilidown-archive/releases/tag/v2.1.1) | 2026-03-25 | [下载 ZIP](https://github.com/jasonjiang20100325-pixel/bilidown-archive/releases/download/v2.1.1/Bilidown-v2.1.1-Windows-x64.zip) | [校验值](https://github.com/jasonjiang20100325-pixel/bilidown-archive/blob/v2.1.1/checksums/SHA256SUMS.txt) · [源码](https://github.com/jasonjiang20100325-pixel/bilidown-archive/tree/v2.1.1/source) |
| [v2.0.15](https://github.com/jasonjiang20100325-pixel/bilidown-archive/releases/tag/v2.0.15) | 2025-01-23 | [下载 ZIP](https://github.com/jasonjiang20100325-pixel/bilidown-archive/releases/download/v2.0.15/Bilidown-v2.0.15-Windows-x64.zip) | [校验值](https://github.com/jasonjiang20100325-pixel/bilidown-archive/blob/v2.0.15/checksums/SHA256SUMS.txt) · [源码](https://github.com/jasonjiang20100325-pixel/bilidown-archive/tree/v2.0.15/source) |

## 运行

1. 下载表格里的 ZIP，完整解压到一个可写目录。保留 `bin` 和 `static` 文件夹。
2. 双击 `bilidown.exe`。浏览器没有自动打开时，手动访问 `http://127.0.0.1:8098/`。
3. 用完后右击系统托盘图标，选择「退出应用」。两个版本共用同一端口，请一次只开一个。

> [!IMPORTANT]
> 原版服务[监听 8098 端口](source/server/main.go)，其他设备也可能访问。请勿对公网或不受信任的网络开放此端口。使用后生成的 `data.db` 可能包含登录状态，请勿分享。

平台接口可能已经变化。补档仅核对文件，未测试当前的登录、解析或下载功能。请仅下载有权使用的内容。

## 如何核对

在下载目录打开 PowerShell，执行以下命令，将结果与[该版本的 SHA-256](checksums/SHA256SUMS.txt) 比较。

```powershell
Get-FileHash .\Bilidown-v2.1.1-Windows-x64.zip -Algorithm SHA256
```

从本地安装目录中只取主程序、FFmpeg 和 5 个网页资源。逐一比对[原发行包镜像](https://sourceforge.net/projects/bilidown.mirror/files/v2.1.1/)后，确认 [7 个文件](checksums/v2.1.1-files.txt) 全部相同。补档增加了说明、许可和文件校验清单，因而整个 ZIP 的哈希与原 ZIP 不同。包内没有运行数据库或个人下载文件。

## 来源与许可

- 原项目为 [iuroc/bilidown](https://github.com/iuroc/bilidown)，使用 [Apache License 2.0](LICENSE)。当前快照对应 **v2.1.1**，可通过[保留该提交的分支仓库](https://github.com/Linn996/bilidown/tree/feeba0d1aa0e831bdb31d9ae6f201e5117e4e657)查阅原始内容。
- [source/](source/) 收录程序内嵌提交号 `feeba0d1aa0e831bdb31d9ae6f201e5117e4e657` 对应的源码。为避免传播上游测试中的设备与请求样例，省略了 `server/bilibili/wbi_test.go`。其余文件保持原样。发布的程序来自历史发行版，未重新编译。
- 独立的 [FFmpeg](https://ffmpeg.org/) 使用 LGPL-3.0-or-later。[下载 FFmpeg 源码和构建资料](https://github.com/jasonjiang20100325-pixel/bilidown-archive/releases/download/v2.1.1/FFmpeg-85386c36e3-source.zip)，其中包含上游提交 [85386c36e3](https://github.com/FFmpeg/FFmpeg/tree/85386c36e331d1387a3ac0f322e3774c1b55dc26)、编译参数与可追溯的外部库。部分外部库版本由历史构建记录推定，尚未验证可逐字节重建。其他依赖声明随 Windows ZIP 一并提供。
