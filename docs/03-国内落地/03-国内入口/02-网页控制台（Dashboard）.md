# Hermes Agent Dashboard 网页控制台｜启动与远程访问

<a id="hermes-agent-dashboard-网页控制台启动与远程访问"></a>

**首次安装且还没运行 Gateway？** 在安装 Hermes 的机器上运行 `hermes webapp`，用它打开的页面或终端输出的一次性链接登录。新配置默认监听 `127.0.0.1:9120`。如果你原来用的是 `hermes dashboard`，请先查状态，旧地址 `127.0.0.1:9119` 可能已经由 Gateway 接管。

<a id="先记住这页的核心判断"></a>
<a id="最短决策"></a>

## 先确认 9119 和 9120 分别由谁提供

[Hermes Agent v1.1.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0) 仍提供旧 Dashboard，官方已将其标为弃用。升级过、有机器人正在运行或需要远程访问时，在原来的系统账号和配置环境下先执行以下查询。

```bash
hermes --version
hermes webapp --status
hermes dashboard --status
```

- **Webapp 已运行**，按状态显示的地址连接。迁移可能保留 9119，端口号本身不能区分两个入口。
- **仅旧 Dashboard 在运行**，可[继续登录旧面板](#怎么启动-dashboard)。准备切换时先[预览迁移](#迁移前先看哪些服务会变化)。
- **两个入口都没启动**，新安装优先使用下方的 Webapp。若命令无法识别，运行 `hermes --help` 核对当前版本，或查看[安装与更新排障](/docs/issues/install-environment)。

<a id="它适合谁"></a>
<a id="它到底是什么不是什么"></a>
<a id="它是什么"></a>

## 本机启动 Gateway Webapp

Webapp 把 [Hermes 桌面版](/docs/start/personalize/desktop-app) 的工作区放进浏览器，聊天在 Gateway 上运行。**这条启动命令可能修改配置、构建前端、启动或重启 Gateway。** 已有消息服务或活动会话时，先确认可中断时段。

```bash
hermes webapp
```

默认本机模式下，一次性登录链接有效期为 60 秒。链接过期或已经使用过，就重新获取。登录后确认能看到预期账号的会话。若设置了公开地址或外部监听，按已配置的认证方式登录。

<a id="风险点与默认建议"></a>

## 用 SSH 从本机访问 VPS 上的控制台

1. **在 VPS 上**查状态，确认服务只监听回环地址，记下实际端口。以下示例假设它是 9120。
2. **在自己的电脑上**将 `user@vps.example.com` 换成 SSH 登录目标，执行下面的命令，保持终端打开。若实际端口是 9119，把两处 9120 都换成 9119。

```bash
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:9120:127.0.0.1:9120 user@vps.example.com
```

3. **回到 VPS 的交互式终端**，使用 Webapp 时执行 `hermes webapp --no-open`，使用旧面板时执行 `hermes dashboard --no-open`。只选正在用的那一个。
4. **在自己电脑的浏览器里**打开刚生成的完整链接。使用结束后关闭隧道。不要把一次性链接发到群里、工单或截图中。

提示 `Address already in use` 时先检查本机端口冲突。出现 `Connection refused` 时核对 VPS 上的监听端口和进程。能看到登录页却进不去时，先检查链接有效期、账号和认证方式，保留防火墙设置。

## 怎么启动 Dashboard

老版本或已有部署可以继续运行旧命令。默认本地地址为 `http://127.0.0.1:9119`，直接输入地址可能只看到登录提示。请从终端启动并使用它生成的登录链接。

```bash
hermes dashboard
```

首次启动链接有效期为 60 秒。面板已经在运行时，再次执行会签发一个有效期为 30 秒的新链接。重启后请重新登录。如果状态显示端口已由 Gateway 接管，改用 Webapp。

## 迁移前先看哪些服务会变化

```bash
hermes gateway migrate --backends
```

这一步仅预览。对照输出检查旧服务的启动方式、端口、Gateway 和需要保留的配置。确认备份及回退方式后再安排切换。`--apply` 会执行迁移，日常登录无需添加它。

<a id="启动前你要知道的依赖"></a>

## 控制台打不开或聊天不可用

- **找不到命令**，检查当前终端的 PATH、系统账号与安装渠道。依赖报错时先运行 `hermes doctor` 和 `hermes pm doctor`，记录第一条失败信息。
- **面板能开，旧 Chat 标签不可用**，旧面板的嵌入式终端依赖 POSIX PTY，可在 Linux、macOS 或 WSL2 中使用。原生 Windows 优先试 Webapp。
- **页面能打开，发送消息失败**，检查[模型配置](/docs/china/models)和[Gateway 状态](/docs/issues/gateway-messaging)。先确认故障发生在哪一层，再决定是否调整配置。

## Dashboard 主线图

下图展示旧版管理面板的操作路径。新版 Webapp 的入口和端口以上面的状态查询为准。

![Dashboard 主线图](./assets/dashboard-entry-structure-v2.webp)

## Dashboard 里到底能做什么

<a id="1status"></a>

- **Status** 用于查看当前运行状态，核对正在使用的环境。

<a id="2config"></a>

- **Config** 用于查看和编辑配置，保存前确认选中了正确的配置档案。

<a id="3api-keys"></a>

- **API Keys** 用于管理模型凭据，排障时只记录是否已配置。

<a id="4sessions"></a>

- **Sessions** 用于查找历史会话，找不到时先检查账号和配置目录。

<a id="5logs-analytics-cron-skills"></a>

- **Logs、Analytics、Cron 和 Skills** 分别用于检查日志、用量、定时任务和技能。

<a id="它不是什么"></a>
<a id="dashboardcliapi-server-到底怎么分"></a>
<a id="默认建议"></a>

## FAQ

### 1. Dashboard 和 Open WebUI 是不是同一个东西？

Dashboard 是 Hermes 旧版管理面板。需要独立聊天前端和 API 服务时，查看 [API 服务与 Open WebUI](/docs/china/entry/api-service-open-webui)。

### 2. Dashboard 能不能替代 CLI？

启动、诊断和迁移仍建议用[命令行（CLI）](/docs/china/entry/cli)，便于看到错误输出和实际运行的版本。

### 3. 为什么很多配置改完没有立刻生效？

先检查编辑的配置与运行中的 Gateway 是否属于同一环境。Webapp 的监听设置在 Gateway 启动时读取，涉及重启时先安排维护时间。

### 4. Dashboard 适不适合直接暴露到公网？

个人访问优先使用回环地址和 SSH 隧道。多人远程使用请先阅读 [Webapp 认证说明](https://github.com/NousResearch/hermes-agent/blob/v1.1.0/apps/docs/content/en/user-guide/features/webapp-auth.md)，配置登录和 HTTPS。旧参数 `--insecure` 已不能关闭公开监听的认证。

## 官方依据

2026-12-24 对照 v1.1.0 的 [CLI 参考](https://github.com/NousResearch/hermes-agent/blob/v1.1.0/apps/docs/content/en/reference/cli-commands.md) 和 [Dashboard 迁移说明](https://github.com/NousResearch/hermes-agent/blob/v1.1.0/apps/docs/content/en/user-guide/features/web-dashboard.md) 核对，未实测远程登录或迁移。

<a id="国内入口关联路径"></a>

## ➡️ 下一步

返回[国内入口总览](./01-总览.md)，或继续配置[飞书](/docs/china/entry/feishu)。
