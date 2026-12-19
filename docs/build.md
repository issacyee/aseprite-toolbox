# 构建 Aseprite

## 版本和构建目标

手动运行和本地构建的默认版本由 [`versions.env`](../tools/aseprite/versions.env) 管理：

```dotenv
ASEPRITE_VERSION=v1.3.18.6
SKIA_VERSION=m124-08a5439a6b
```

首次落地核对日期为 2026-10-25：Aseprite `v1.3.18.6` 是当时[最新正式版](https://github.com/aseprite/aseprite/releases/latest)，其固定 LAF 子模块[要求的 Skia](https://github.com/aseprite/laf/blob/500768cccc6447e3b7816bedbfcb378a5c5222e5/misc/skia-tag.txt) 为 `m124-08a5439a6b`。手动与本地构建不会自动追踪 latest；定时构建会跟随上游最新正式版，见[定时跟随上游](#定时跟随上游)。

| target | GitHub runner | 架构 |
| --- | --- | --- |
| `windows-x64` | `windows-2022` | x64 / MSVC |
| `linux-x64` | `ubuntu-24.04` | x64 / Clang、libstdc++ |
| `macos-arm64` | `macos-15` | Apple Silicon |
| `macos-x64` | `macos-15-intel` | Intel |

使用原生 runner 编译，各平台配置基于[对应版本的上游安装说明](https://github.com/aseprite/aseprite/blob/v1.3.18.6/INSTALL.md)。构建类型固定为 `Release`，Lua scripting 开启，上游测试和 ccache 关闭。设置 `CMAKE_POLICY_VERSION_MINIMUM=3.5`，兼容 runner 上的 CMake 4 与上游部分依赖的旧策略声明。macOS 部署目标分别为 arm64 的 11.0 和 Intel 的 10.14；部署目标不代表已在这些旧系统上验证。

## 在 GitHub Actions 中构建

打开 **Actions → Build Aseprite → Run workflow**，选择含有这些 workflow 的分支。当前仓库使用 `master`。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `target` | `all` | 全部四个平台，或表中的一个 target |
| `aseprite_version` | 空 | 使用固定值；可填写完整的上游 tag，如 `v1.3.18.6` |
| `skia_version` | 空 | 使用固定值；覆盖 Aseprite 时需同步填写兼容的 Skia tag |
| `publish_release` | `true` | 成功后发布；关闭则仅保存 Artifact |

输入通过环境变量传递，再由脚本校验，版本字符串不能作为任意命令或路径使用。脚本会确认源码确为指定 tag，并核对其中 `laf/misc/skia-tag.txt` 与所选 Skia 一致。版本号格式合法但不存在、依赖不匹配或下载失败时，构建会失败，不发布该次产物。

### 定时跟随上游

工作流同时带有 `schedule`，每 15 分钟通过 GitHub API 检查 `aseprite/aseprite` 的[最新正式版 Release](https://github.com/aseprite/aseprite/releases/latest)（`releases/latest` 不包含 draft 和 prerelease）：

1. 若本仓库已经存在 `aseprite-<上游 tag>` Release，则跳过本次定时构建。
2. 否则读取上游 tag 中固定的 `laf` 子模块提交，再从 `aseprite/laf` 对应提交的 `misc/skia-tag.txt` 读取 Skia 版本。
3. 版本格式校验通过后，构建全部四个平台并执行完整验证；全部平台成功后自动发布 Release。

定时构建不会回写 `versions.env`；手动运行和本地构建仍默认读取其中的固定版本。如需让手动默认值同步到新版本，按[更新固定版本](#更新固定版本)操作。

定时触发只在默认分支生效，且 GitHub 会在公开仓库连续 60 天没有仓库活动后停用定时工作流，需要在仓库的 **Actions** 页面重新启用。`schedule` 的实际触发时间也可能因平台负载而延迟。工作流级 concurrency 会让同一时间只运行一个构建流程，后续等待的任务看到 Release 已存在时会直接跳过，避免重复构建。

### 打包与验证

共用 [`build.sh`](../tools/aseprite/build.sh) 下载源码及固定子模块、下载对应平台的预编译 Skia，然后使用 CMake / Ninja 编译。每次构建使用 `.work/aseprite/` 下的新目录，避免混入旧构建文件。

每个平台同时生成免安装 ZIP 和对应安装包：

| target | 免安装包 | 安装包 | 安装包说明 |
| --- | --- | --- | --- |
| `windows-x64` | `Aseprite-<version>-windows-x64.zip` | `Aseprite-<version>-windows-x64-installer.exe` | Inno Setup 安装程序；安装到 Program Files，创建开始菜单快捷方式、卸载项和可选桌面快捷方式 |
| `linux-x64` | `Aseprite-<version>-linux-x64.zip` | `Aseprite-<version>-linux-x64.deb` | Debian / Ubuntu 包；安装到 `/usr/lib/aseprite`，提供 `/usr/bin/aseprite`、桌面入口和图标，并声明图形运行库依赖 |
| `macos-arm64`、`macos-x64` | `Aseprite-<version>-<target>.zip` | `Aseprite-<version>-<target>.dmg` | 包含 `Aseprite.app`、指向 `/Applications` 的符号链接和 `build-info.txt`，可拖入 Applications 安装 |

- ZIP 中，Windows / Linux 保留程序、`data/` 和随构建生成的运行库；macOS 保留完整的 `Aseprite.app`，避免打包指向 runner 临时目录的绝对符号链接。程序旁创建 `aseprite.ini`，以便携配置运行。
- 安装包不包含便携配置 `aseprite.ini`，安装后使用 Aseprite 默认的用户配置目录。macOS 安装包中的应用会在去掉 `aseprite.ini` 后重新签名。
- macOS 构建会在打包前执行 ad-hoc 签名（`codesign --force --deep --sign -`），用于保证 Apple Silicon 可以运行；当前没有 Developer ID 签名和 Apple 公证，从网络下载后首次打开可能需要在 Finder 中右键选择 **Open** 或在系统设置中允许。

`build-info.txt` 记录 Aseprite tag / commit、Skia tag、目标、工具箱提交、构建时间和运行链接；它位于 ZIP 根目录、Windows 安装目录、DMG 根目录和 DEB 的 `/usr/share/doc/aseprite/` 中。上游附带的许可与作者文件随 `data/` 保留。

打包后会在新目录解压 ZIP，检查可执行权限、`data/gui.xml`、程序版本，并用解压后的程序执行 Lua 批处理，创建并保存一个 PNG。随后生成并检查安装包：Windows 编译 Inno Setup 脚本并确认输出存在；Linux 用 `dpkg-deb` 解包检查文件布局并运行程序确认版本；macOS 用 `hdiutil verify` 校验 DMG。只有 ZIP 和安装包都通过检查后，两个产物才会复制到 `dist/` 并上传为 Artifact。

### 下载和发布

- 每个成功的平台保存独立 Artifact，名称为 `aseprite-<target>`，包含该平台的免安装 ZIP 和安装包，保留 30 天。即使其他平台失败，成功平台的 Artifact 仍可下载。
- 本次选择的全部目标成功，且开启发布（定时构建固定发布）后，发布任务才会运行。构建任务只有仓库读取权限，发布任务使用 `GITHUB_TOKEN` 的 `contents: write` 权限。
- 每个上游版本对应一个 Release，例如 `aseprite-v1.3.18.6`，与未来工具自身的版本分开。首次发布先建 draft，上传成功后公开；同版重建只替换本次所选平台的同名附件，保留其他附件。
- 发布任务按 Aseprite 版本使用 concurrency，避免并发修改同版附件。GitHub concurrency 只保留一个运行中和一个等待中的任务，多次快速提交发布可能替换较早的等待任务；其构建 Artifact 仍保留。
- 每个平台的 ZIP、安装包和 `build-info.txt` 分别记录各自的构建信息。同一 Release 可能包含不同时间、不同工具箱提交构建的附件。
- 附件上传使用覆盖模式，不具备跨附件事务性。发布途中网络失败时查看日志并重跑发布任务；已上传的同名附件可能已更新。

## 本地构建

需要 Bash、Git、curl、CMake、Ninja、目标平台的原生 C++ 环境和安装包工具。依赖安装方式参考上游安装说明及 workflow 中对应平台的步骤：

- Windows：已初始化 MSVC x64 环境的 Git Bash，以及 Inno Setup 6（`ISCC.exe` 在 PATH 中或安装在默认目录）。
- Linux：Clang、workflow 列出的开发库和 `dpkg-deb`。
- macOS：Xcode / SDK，确认 `xcrun` 可用；使用系统自带的 `codesign` 和 `hdiutil`。

在仓库根目录运行：

```bash
# 只解析默认版本和四平台矩阵，不联网、不编译。
bash tools/aseprite/build.sh resolve

# 在本机原生构建一个目标，替换为与主机相符的 target。
bash tools/aseprite/build.sh build --target windows-x64

# 临时覆盖版本；这里展示与初始固定值相同的兼容组合。
bash tools/aseprite/build.sh build --target linux-x64 \
  --aseprite-version v1.3.18.6 --skia-version m124-08a5439a6b
```

本地构建只输出经过验证的 `dist/*.zip` 和对应安装包，不创建 Release。不支持跨平台编译；`all` 只用于解析矩阵或 Actions 输入。

## 更新固定版本

定时构建自动跟随上游最新正式版；以下步骤用于更新手动运行与本地构建的默认版本，或在不等待定时检查时立即验证某个新版本。

1. 查看 [Aseprite 最新正式版](https://github.com/aseprite/aseprite/releases/latest)，选择明确的版本 tag。
2. 查看该 tag 固定的 `laf` 子模块，再读取其中的 `misc/skia-tag.txt`。Skia 跟随所选 Aseprite 的依赖要求。
3. 在 [Skia Releases](https://github.com/aseprite/skia/releases) 确认所需四个平台的 Release 包都存在。
4. 同步更新 `versions.env` 的版本组合和本文的默认值、核对记录，参考新版本的 `INSTALL.md` 检查编译选项。
5. 先运行轻量检查，再手动构建 `all` 并关闭 `publish_release`，检查四个平台的 ZIP 和安装包。需要发布时重新运行并开启发布。

覆盖 tag 只改变本次构建，不回写固定版本。不保证任意历史版本都能使用现有编译参数。

## 检查与排错

日常 push、PR 和手动 **Check toolbox** 运行 actionlint、`bash -n`、ShellCheck，并校验默认矩阵、单平台选择、版本覆盖与无效输入。日常检查不下载 Aseprite、不触发完整编译；真实构建与安装包验证随手动运行或定时跟随上游执行。脚本文件通过 `.gitattributes` 固定使用 LF。

| 问题 | 检查方式 |
| --- | --- |
| 版本不存在或下载失败 | 确认上游 tag、Skia 附件名及下载日志 |
| Skia 版本不匹配 | 按错误中提示的 tag 更新配置或本次输入 |
| Windows 找不到 `cl.exe` | 初始化 MSVC x64 环境后启动 Git Bash |
| Windows 找不到 `ISCC.exe` | 安装 Inno Setup 6，确认 `iscc` 在 PATH 中或位于默认安装目录 |
| Linux 找不到 `dpkg-deb` | 安装 `dpkg` 软件包 |
| macOS 资源缺失或不可执行 | 保留完整 `.app`，查看解压后检查的输出 |
| macOS 首次打开下载的 DMG 应用被拦截 | 使用右键 **Open** 或系统设置允许；当前构建未公证 |
| 原生目标不匹配 | 使用与系统、架构对应的 target / runner |
| 定时构建没有触发 | 确认 workflow 位于默认分支、定时工作流未被 GitHub 停用，且本仓库尚无上游最新版本的 Release |
| 无法发布 | 检查全部目标是否成功、发布开关、仓库写权限和发布任务日志 |
| 修改代码后没有自动编译 | 完整编译由手动触发或定时上游检查触发，push / PR 只进行轻量检查 |

源码、依赖、解压检查文件和安装包暂存目录保留在忽略的 `.work/`，便于本地排错；最终 ZIP 与安装包位于忽略的 `dist/`。本地重复构建会积累工作目录，按需清理。脚本失败不会生成新的已验证产物；若 `dist/` 已有上次同名产物，应结合日志和 `build-info.txt` 确认来源。

首次采用或调整构建流程时，需在 GitHub 上验收四个平台的真实构建，覆盖免安装 ZIP、各平台安装包、定时跟随上游、仅 Artifact、首次 Release、同版单平台替换和部分目标失败等场景。静态检查通过不代表四个平台已经构建通过。
