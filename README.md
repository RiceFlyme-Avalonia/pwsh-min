# pwsh-min · PowerShell 7 极简绿色运行时

[![PowerShell 7.6.6](https://img.shields.io/badge/PowerShell-7.6.6-5391FE?logo=powershell&logoColor=white)](https://github.com/PowerShell/PowerShell)
![Platform](https://img.shields.io/badge/Windows-x64-0078D4?logo=windows&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)
[![Release](https://img.shields.io/github/v/release/RiceFlyme-Avalonia/pwsh-min)](https://github.com/RiceFlyme-Avalonia/pwsh-min/releases/latest)

`pwsh-min` 是基于 **Microsoft PowerShell 7.6.6** 整理的 **Windows x64 绿色便携运行时**（`pwsh.exe`），无需安装、解压即用。主要用于 **Windows PE 环境且系统没有 `powershell.exe` / `pwsh.exe`** 时，为 RiceFlyme 系列工具（PE 硬盘安装、备份还原、UUP 系统分发、Office / 应用安装等）提供脚本执行能力。

> 本仓库仅做统一目录布局与发布打包，PowerShell 本体版权归 Microsoft Corporation 所有，遵循 [MIT License](https://github.com/PowerShell/PowerShell/blob/master/LICENSE.txt)；压缩包内已附带官方 `LICENSE.txt` 与 `ThirdPartyNotices.txt`。

## 下载

前往 [Releases 页面](https://github.com/RiceFlyme-Avalonia/pwsh-min/releases/latest) 下载：

- `pwsh-min-7.6.6-win-x64.zip`：约 48 MB，解压后约 116 MB（285 个文件）

解压后得到 `pwsh-min` 文件夹，其中包含 `pwsh.exe`。

## 放置方式（自动查找顺序）

工具在 PE 下会按以下顺序查找 `pwsh-min\pwsh.exe`（兼容旧的 `pwsh\pwsh.exe` 布局，以及“目录本身就是 `pwsh-min`、`pwsh.exe` 直接在目录内”的情况）：

1. 程序所在目录；
2. 程序目录下的 `config` 子目录；
3. 程序目录的父目录；
4. 程序所在盘根的 `PEtools`、`software` 文件夹；
5. 系统盘根的 `PEtools`、`software` 文件夹。

推荐把 `pwsh-min` 放到：

- **套装根目录**：多工具共享一份，各工具通过“父目录”自动命中；
- 或单个工具的 **exe 同级目录**；
- 或盘根 `PEtools` / `software` 目录。

找不到 `pwsh-min` 时，工具会继续尝试系统 PowerShell（`WindowsPowerShell\v1.0\powershell.exe`）与 PATH 中的 `pwsh`；仍不可用则降级为原生 WMI 或无操作，部分依赖脚本的功能在 PE 下不可用。

## 与各工具 Release 的关系

- 各工具的 GitHub Release zip **默认不内置** `pwsh-min`，避免每个包重复约 116 MB。
- 套装版在套装根目录共享一份 `pwsh-min`。
- 使用各工具的发布脚本时可加 `-IncludePwsh` 开关，把运行时复制到发布目录的 `pwsh-min\` 后再压缩成 PE 自包含单包。
- 也可以使用微软官方完整 PowerShell 7 运行时替代，按上述 `pwsh-min` 目录布局放置即可：<https://github.com/PowerShell/PowerShell/releases>

## 校验

`pwsh-min-7.6.6-win-x64.zip`（47.93 MB）的 SHA256：

```
aa20b78ea5c9d1c2ab73093b6e2577b288a7e6a1048d6a0e5f3b6bab95790bf0
```

## 版本

| pwsh-min 版本 | 基于 PowerShell | 发布日期 |
|---|---|---|
| v7.6.6 | 7.6.6（7.6.6.500） | 2026-12-31 |

## 许可

PowerShell 为 MIT License，Copyright (c) Microsoft Corporation。本仓库的打包说明文档以 MIT 发布。
