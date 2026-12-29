# 📦 04-Hermes Agent 安装教程｜Windows、macOS、Linux 与验证

在 Windows、macOS 或 Linux 上安装 Hermes Agent，先选图形桌面或命令行。想直接打开窗口聊天，按下表核对系统和处理器，再下载 [v1.1.1 桌面包](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1#desktop-downloads)。在 VPS 上运行，选终端安装器；已有后端可以从[桌面应用](/docs/start/personalize/desktop-app)连接。

桌面版打开后，选好模型并发送一条测试消息。命令行安装后，重新打开终端，运行 `hermes --version` 和 `hermes doctor`，再按[国内模型配置](/docs/china/models)验证首次回复。

按症状排查：[脚本下载失败](/docs/issues/install-environment#faq-install-script-fails) · [依赖下载卡住](/docs/issues/install-environment#faq-china-mirror) · [找不到 hermes 命令](/docs/issues/install-environment#faq-command-not-found) · [模型返回 401、403 或 404](/docs/issues/provider-endpoint)。

## 🧭 先选对应系统与入口

| 环境 | 官方入口 | 注意事项 |
|---|---|---|
| Windows 11 22H2 及以上 | Microsoft Store 或 `.appinstaller` 安装 MSIX，也可用 PowerShell | 商店和 MSIX 桌面包要求 x64 或 ARM64，运行 `winver` 查看系统版本 |
| Windows 10 或 Windows 11 22H2 之前的版本 | 原生 PowerShell 或 WSL2 | 在 PowerShell 用 `install.ps1`，在 WSL2 终端用 `install.sh`，二选一 |
| macOS Apple Silicon | macOS 13 及以上可下载 DMG，拖入“应用程序” | 较旧系统用终端安装器 |
| macOS Intel | 在终端运行 `install.sh` | Apple Silicon 桌面包不适用 |
| Linux 桌面 | 终端安装器，或按架构选 AppImage | x86_64 需 glibc 2.35+，ARM64 需 2.39+，同时检查 FUSE 支持 |
| Linux 服务器 / WSL2 | 终端运行 `install.sh` | 无图形环境无需安装桌面包 |
| Docker | 官方镜像与持久数据挂载 | 见[VPS 自托管与 Docker 升级](../05-实战应用/06-VPS%20自托管%20Hermes.md) |

桌面包清单以对应版本的发布页为准。安装条件和原生 Windows 功能限制见[官方安装指南](https://hermesagent.com/docs/getting-started/installation)。连接远端时请分别记录桌面应用和服务器上 Agent 的版本。

## ⚡ 使用官方安装器

### Linux / macOS Apple Silicon / WSL2

先确认终端连的是要安装的电脑或服务器。仅在 Debian / Ubuntu 缺少依赖时运行下面两行，macOS 跳过这一步。

```bash
sudo apt update
sudo apt install -y git curl xz-utils
```

在 Linux、macOS（包括 Intel Mac）或 WSL2 终端运行：

```bash
curl -fsSL https://hermesagent.com/install.sh | bash
```

### Windows 原生 PowerShell

```powershell
iex (irm https://hermesagent.com/install.ps1)
```

![历史终端安装示意图](../../assets/rm2-2-install-hermes-01-install-command-running.webp)

官方不支持 PyPI / `pip install hermes-agent`、`uv tool install hermes-agent` 发行安装，也不支持 `brew install hermes-agent` 路线。不要把同名第三方包当官方软件。

## 🔄 安装后重新加载 shell

Bash 可运行 `source ~/.bashrc`，Zsh 可运行 `source ~/.zshrc`；不确定时重新打开终端。Windows 原生关闭并重新打开 PowerShell。不要在 PowerShell 中执行 Bash 的 `source` 命令。

## ✅ 分层验证

以下命令检查终端里的 CLI。只使用桌面应用时，先在窗口内确认所选后端和模型能正常回复。

```bash
hermes --version
hermes doctor
```

![历史版本与环境检查示意图](../../assets/rm2-2-install-hermes-02-version-and-doctor-success.webp)

> 旧图中的界面与命令是历史示意，按本文 `hermes --version` 和当前安装版本实际输出验收，不把截图当成这次安装已经通过的证据。

版本命令成功证明 CLI 可启动；doctor 输出需要逐条看结果，能运行 doctor 不代表所有依赖、凭据与外部网络都通过。没有配模型时，先继续下一页，不必把所有可选工具一口气启用。

### 配置入口

```bash
hermes setup       # 总配置向导
hermes model       # 只设置 provider、凭据与模型
```

`hermes setup --portal` 是 Nous Portal 登录、模型和工具网关配置路线，是否可用、包含哪些权益以对应账户为准；不等于免除全部外部调用费用。配好自己的 provider 后，再发送一条最小问题并核对实际模型与用量。

已经用终端安装并希望切到桌面，可执行 `hermes desktop`。完整模型、文件任务与办公验收见[桌面版教程](../03-玩出花样/07-用桌面端操作%20Hermes.md)。

## 🩺 失败时只检查对应层

| 现象 | 先检查 | 继续条件 |
|---|---|---|
| 安装脚本取不到 | 下载域名、网络与第一条错误 | 能获取官方脚本 |
| 依赖或原生模块安装失败 | 完整错误、工具链、下载源与架构 | 依赖安装完成 |
| `hermes` 找不到 | 新 shell、PATH、安装器是否成功结束 | 版本命令能运行 |
| doctor 报错 | 对应的必需依赖或配置项 | 影响下一步的阻塞已解决 |
| 窗口能打开但模型不回复 | provider、模型 ID、Key、余额与网络 | 最小问答成功且来源可核对 |

国内环境要分别判断脚本、依赖、模型与消息平台的可达性。不要用替换成来源不明脚本的办法掩盖失败；排障见[安装更新与环境问题](../../05-遇到问题/02-安装更新与环境问题.md)。资源需求取决于浏览器、并发、本地模型和文件任务，不能把“2 GB 必够”作为通用门槛。

## 旧版本升级与兼容性记录

CLI 用 `hermes update` 或官方安装器，Store 通过商店更新，Docker 和 Cloud 按各自渠道更新。下文的 [v0.23.1 安装说明](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.1)保留历史环境要求，本次未执行安装、升级或模型调用。

历史问题单独保留：v0.22.2 曾纠正 v0.22.1 的错误发行，并记录“曾在 v0.22.1 Gateway 下运行的会话，在 v0.22.2 无法删除”。这是该版本的限制，不能仅据新版本号直接判定旧会话迁移已经修复；先备份配置和会话，再按自己的渠道验证，避免以删除数据作为排障手段。

固定 v0.23.1 文档的一方安装器由 **PM 管理运行时，使用 Python 3.14**；它依据锁文件准备工具，不是直接采用系统里任意 Node/Python。旧 v2026.9.24 的 `>=3.11,<3.14` 仅是本文历史操作基线，不要用它降级或替换新安装器的托管环境。源码构建与完整桌面包也不同：完整包不需要首次构建基础运行时，源码构建才按对应版本准备工具链。[固定提交安装说明](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/website/docs/getting-started/installation.md)

v0.21.7 官方源码安装更新默认跟随 stable；已领先 latest 时不降级，main 需明确选择，fork／mirror 仍保持 main。Store／MSIX／bundled 包按自身渠道更新，不能统一套用源码更新器。完整边界见[最新版本与更新通道](/docs/reference/latest-features)。

插件安装时搜不到新插件、仍得到旧目录固定版本？v0.23.0 及更早客户端可能遇到目录大小上限回退，先核对[插件目录排障](/docs/issues/tools-skills-mcp#plugin-catalog-fallback)，不要靠反复重装解决。

## 📖 官方依据

- [官方安装指南](https://hermesagent.com/docs/getting-started/installation)和 [v1.1.1 发布清单](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1#desktop-downloads)。
- [固定标签安装说明](https://github.com/NousResearch/hermes-agent/blob/v2026.9.24/website/docs/getting-started/installation.md)。
- [固定标签平台支持](https://github.com/NousResearch/hermes-agent/blob/v2026.9.24/website/docs/getting-started/platform-support.md)。
- [固定标签 Windows 功能矩阵](https://github.com/NousResearch/hermes-agent/blob/v2026.9.24/website/docs/user-guide/windows-native.md)。
- [固定标签 Python 要求](https://github.com/NousResearch/hermes-agent/blob/v2026.9.24/pyproject.toml)。

## ➡️ 下一步

- 下一步：[05-配好 AI 大模型并完成第一次互动](./05-配好%20AI%20大模型并完成第一次互动.md)
- 已收到第一条回复：[设置偏好和记忆](/docs/start/personalize)
- 回到：[01-先跑起来](./01-总览.md)
- 桌面主线：[安装与办公实战](../03-玩出花样/07-用桌面端操作%20Hermes.md)
