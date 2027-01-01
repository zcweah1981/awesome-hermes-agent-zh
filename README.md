<h1 align="center">
  <img src="./assets/hermes-logo.webp" alt="Hermes Agent 中文站 Logo" width="36" height="36" align="absmiddle" style="vertical-align: -0.14em; border-radius: 9px;">
  Hermes Agent 中文站
</h1>

<div align="center">

**社区维护的 Hermes Agent 中文实战指南**

初次使用 Hermes？跟着教程完成安装，发起第一次对话。已经装好了？按下面的任务查配置、找示例或排查故障。

<a href="https://hermes-zh.com/"><strong>🌐 访问 Hermes 中文站</strong></a>

桌面版主线：[安装、国内模型与办公实战](./docs/01-从这开始/03-玩出花样/07-用桌面端操作%20Hermes.md)。
近期变化：[最新功能与版本边界](./docs/06-reference/12-最新功能与版本边界.md)（稳定版与主干分别说明）。

在线版核心入口：
[从这开始](https://hermes-zh.com/docs/start) ·
[现成方案](https://hermes-zh.com/docs/solutions) ·
[国内落地](https://hermes-zh.com/docs/china) ·
[OpenClaw 迁移](https://hermes-zh.com/docs/openclaw) ·
[遇到问题](https://hermes-zh.com/docs/issues) ·
[个人 AI 助理 · Personal Agent](https://hermes-zh.com/docs/personal-agent)

[内容版本说明](./RELEASE_NOTES.md)：查看近期内容变化、对应提交与在线入口

[授权范围与例外](./LICENSE.md) · 原创文档 CC BY-SA 4.0 · 自有脚本与原创代码示例 MIT

[![link-check](https://github.com/zcweah1981/awesome-hermes-agent-zh/actions/workflows/link-check.yml/badge.svg)](https://github.com/zcweah1981/awesome-hermes-agent-zh/actions/workflows/link-check.yml)

[🚀 01-从这开始](./docs/01-从这开始/总览.md) · [🧰 02-现成方案](./docs/02-现成方案/01-总览.md) · [🇨🇳 03-国内落地](./docs/03-国内落地/01-总览.md) · [🔄 04-从OpenClaw过来](./docs/04-从OpenClaw过来/01-总览.md) · [🩺 05-遇到问题](./docs/05-遇到问题/01-总览.md) · [📚 06-reference](./docs/06-reference/01-总览.md)

</div>

<p align="center">
  <img src="./assets/readme-hero-hub.webp" alt="Hermes Agent 中文站首页主视觉：AI Agent 全流程实践指南，从这开始、国内落地、OpenClaw 迁移三大入口" width="100%">
</p>

## ✨ 这是什么

Hermes Agent 中文站，是一套围绕 Hermes Agent 的中文实战文档入口。

它重点解决 3 件事：
- 帮第一次接触 Hermes 的人，先跑通第一轮
- 帮已经有明确目标的人，直接找到最短入口
- 帮已经开始长期使用的人，继续往定制、集成、自动化和系统化搭建走

如果你不想在英文文档、零散 issue、社区碎片和旧工作流之间来回跳，这个仓库就是你的中文主入口。

> 先判断自己现在处于哪个阶段，再点进对应模块，会比从头硬读完整站更高效。

## ⚡ 30 秒读懂

- 这是 **Hermes Agent 的中文实战路径**，不是资料堆
- 你可以按目标直接进入，不需要从头硬读全站
- 文档保留 6 个固定模块：上手、方案、国内落地、迁移、排障、参考；[个人 AI 助理](./docs/07-个人AI助理/总览.md)是独立长期文章系列
- README 负责给你入口；真正的细节，在 `docs/` 里逐页展开

### 你可以把这套站点理解成 3 层

1. **入口层**：README / 文档总览，帮你先找方向
2. **执行层**：各模块正文页，帮你一步一步做事
3. **治理层**：governance，说明仓库结构、来源映射和公开边界

## 🧭 先按你的目标选入口

| 你现在最想做什么 | 直接进入 | 你会得到什么 |
|---|---|---|
| 我第一次接触 Hermes，想先跑通一次 | [01-从这开始](./docs/01-从这开始/总览.md) | 按系统选[桌面版安装包](https://hermes-zh.com/docs/start/personalize/desktop-app)，或跟着[命令行安装教程](https://hermes-zh.com/docs/start/get-running/install-hermes)验证安装结果 |
| 我不想自己从零搭，想直接拿现成工作流 | [02-现成方案](./docs/02-现成方案/01-总览.md) | 内容创作、办公效率、应用开发等现成方案与可下载包 |
| 我在国内使用，想先把模型、部署、入口方式理顺 | [03-国内落地](./docs/03-国内落地/01-总览.md) | 先选[国内部署方式](https://hermes-zh.com/docs/china/deploy)，再查[国内模型接入指南](https://hermes-zh.com/docs/china/models) |
| 我已经在用 OpenClaw，想判断要不要迁、怎么迁 | [04-从OpenClaw过来](./docs/04-从OpenClaw过来/01-总览.md) | 对比、迁移判断、共存方式、迁移路径与检查清单 |
| 我现在卡住了，想快速定位问题 | [05-遇到问题](./docs/05-遇到问题/01-总览.md) | 脚本失败或找不到命令，查[安装排障](https://hermes-zh.com/docs/issues/install-environment)。控制台打不开，查[Dashboard 启动与访问](https://hermes-zh.com/docs/china/entry/dashboard) |
| 我不是来学概念，我只想查命令/配置/参考 | [06-reference](./docs/06-reference/01-总览.md) | CLI、Slash Commands、Profiles、环境变量、Tools、Toolsets、MCP、Skills 目录 |

<p align="center">
  <img src="./assets/readme-user-routing.webp" alt="Hermes Agent 中文站用户分流区：从这开始、国内落地、从 OpenClaw 过来、文档总览四类入口" width="100%">
</p>

### ✅ 如果你只想最快决定从哪进

- **第一次接触 Hermes** → 直接进 [01-从这开始](./docs/01-从这开始/总览.md)
- **已经有明确任务，想拿现成工作流** → 直接进 [02-现成方案](./docs/02-现成方案/01-总览.md)
- **你在国内环境里使用** → 直接进 [03-国内落地](./docs/03-国内落地/01-总览.md)
- **你本来就在用 OpenClaw** → 直接进 [04-从OpenClaw过来](./docs/04-从OpenClaw过来/01-总览.md)
- **你现在已经卡住** → 直接进 [05-遇到问题](./docs/05-遇到问题/01-总览.md)
- **你只想查命令 / 配置 / 参考** → 直接进 [06-reference](./docs/06-reference/01-总览.md)

## 🧠 为什么很多人会用 Hermes，而不只是普通对话助手

Hermes 的价值，不只是“能聊”，而是更适合长期运行、能力沉淀、背景记忆和外部系统连接。

你可以先记住 4 个关键词：
- **闭环学习**：对话经验可以沉淀成可复用能力
- **多层记忆**：不只记当前会话，还能逐步形成长期背景
- **Skill 演化**：能力不是一次写死，而是能持续优化
- **MCP 扩展**：不只是聊天，还能连接更多工具与外部系统

下面这张图把 **Learning Loop、三层记忆、Skill 自我进化、MCP 连接、低成本后台运行** 和主流工具差异放在同一张图里。它适合先建立整体理解；真正开始操作时，仍然建议从上面的模块入口进入。

<p align="center">
  <img src="./assets/readme-hermes-capability-map.webp" alt="Hermes Agent 能力总览：闭环学习、三层记忆、Skill 自我进化、MCP 连接、低成本部署以及与 OpenClaw 和 Claude Code 的差异" width="100%">
</p>

### 这张图建议这样读

- **左侧看机制**：闭环学习、三层记忆、Skill 自我进化
- **右侧看落地**：低成本部署、自主后台、MCP 连接外部应用
- **底部看差异**：Hermes Agent、OpenClaw、Claude Code 的设计取向不同

如果你已经理解 Hermes 的定位，下一步直接进入 [01-从这开始](./docs/01-从这开始/总览.md)。

## 🛠️ 你会在哪些实战场景里真正用到它

Hermes 不只是一个聊天窗口，它更适合进入这些长期任务和可复用工作流：
- **多 Agent 编排**：把调研、写稿、测试等工作拆给不同 Agent 协同处理
- **MCP 集成**：把 GitHub、数据库、Slack 和更多外部应用接到 Agent 身上
- **个人知识助手**：利用记忆与持续上下文，把长周期调研串起来
- **X/Twitter 工作流**：先读 [X/Twitter 内容与互动助手](./docs/02-现成方案/01-内容创作与发布/05-X-Twitter%20内容与互动助手.md)，再按该页说明用 Hermes Tweet 扩展搜索、资料/时间线读取，以及显式开关保护的发布/关注动作

<p align="center">
  <img src="./assets/readme-scenarios.webp" alt="Hermes Agent 中文站实战场景区：多 Agent 编排、MCP 集成、个人知识助手" width="100%">
</p>

### 这张图更适合回答两个问题

1. **Hermes 不只是聊天，还能进工作流吗？**
2. **它适不适合长周期、多角色、带外部系统的任务？**

如果你想直接看可交付方案，而不是先学原理：
- 进入 [02-现成方案](./docs/02-现成方案/01-总览.md)

如果你想先解决国内使用条件，再决定怎么跑：
- 进入 [03-国内落地](./docs/03-国内落地/01-总览.md)

## 📚 推荐阅读顺序

如果你是第一次来到这里，建议按这个顺序走：

1. 先看 [文档总览](./docs/00-文档总览.md)，知道当前已经开放了哪些内容
2. 再进入 [01-从这开始](./docs/01-从这开始/总览.md)
3. 跑通后，再根据目标分流到：
   - [02-现成方案](./docs/02-现成方案/01-总览.md)
   - [03-国内落地](./docs/03-国内落地/01-总览.md)
   - [04-从OpenClaw过来](./docs/04-从OpenClaw过来/01-总览.md)
4. 过程中卡住了，就回到 [05-遇到问题](./docs/05-遇到问题/01-总览.md)
5. 只想查资料时，直接去 [06-reference](./docs/06-reference/01-总览.md)

### 推荐顺序很简单

- **先跑通**：看 [01-从这开始](./docs/01-从这开始/总览.md)
- **再按目标分流**：方案 / 国内落地 / 迁移
- **卡住就回排障**：看 [05-遇到问题](./docs/05-遇到问题/01-总览.md)
- **只查资料就进参考**：看 [06-reference](./docs/06-reference/01-总览.md)

## ❓ 常见问题

### Hermes Agent 中文站是什么？和官方英文文档是什么关系？

Hermes Agent 中文站是围绕 Hermes Agent 的中文实战文档入口，不是对官方英文文档的翻译。它从中文用户的使用路径出发，提供从安装、国内部署、模型接入到日常上手的完整中文路线。官方英文文档地址：[hermes-agent.nousresearch.com/docs](https://hermes-agent.nousresearch.com/docs)。

### 在国内能用 Hermes Agent 吗？怎么接入国内模型？

可以。国内用户可以直接走 [03-国内落地](./docs/03-国内落地/01-总览.md) 模块，里面有完整的国内云部署、国内模型接入（DeepSeek、阿里云百炼、腾讯云、智谱GLM、MiniMax、Kimi）和国内消息平台入口（飞书、企业微信、钉钉、个人微信）教程。最低门槛起步路线：[DeepSeek 按量计费接口](./docs/03-国内落地/02-国内模型/07-DeepSeek按量计费接口.md)。

### Hermes Agent 支持哪些国内大模型？

当前已整理为接入教程的国内模型路线有：DeepSeek（按量计费接口）、阿里云百炼 Token Plan、腾讯云 Token Plan、智谱 GLM Coding Plan、MiniMax Token Plan、Kimi 登月计划，以及自定义兼容接口（支持 OneAPI / NewAPI / Ollama 等）。详见 [02-国内模型总览](./docs/03-国内落地/02-国内模型/01-总览.md)。

接入前请按对应页面标记核对来源、核验日期和实践范围；未标明的部分按待核验处理。文档或配置复核不代表所有桌面安装、付费 API 和端到端联调均已完成。接入前请按对应页面核对安装渠道、服务权限和当前限制。

### 有没有中文教程或视频？

本仓库就是 Hermes Agent 的完整中文教程。从 [01-从这开始](./docs/01-从这开始/总览.md) 进入，按阶段走即可。目前没有视频教程，所有内容以文档形式组织，每个模块都有明确的"适合谁""解决什么问题""下一步去哪"。

### Hermes 和 OpenClaw 是什么关系？

Hermes 是从 OpenClaw 分支发展出来的独立项目。如果你已经在用 OpenClaw，可以先看 [04-从OpenClaw过来](./docs/04-从OpenClaw过来/01-总览.md)，里面有详细的共存、迁移判断和检查清单。

### 有没有在线版本？

有。本文档也发布在 [hermes-zh.com](https://hermes-zh.com)，支持全文检索和在线阅读。如果你在 GitHub 上浏览不太方便，可以直接去在线版。

## 🔎 工具比较的版本边界

OpenClaw 也支持后台会话与恢复，不应概括为只能按需启动；Hermes 桌面与插件入口也应按版本核对。能力图保留作概念示意，不代替当前产品矩阵。选型请读[版本化比较](./docs/04-从OpenClaw过来/02-OpenClaw%20和%20Hermes%20的关系.md)，先验证自己的工作流再决定是否迁移。

## 🧱 仓库与治理

这个仓库不只是放文档正文，也明确区分了：
- 什么属于公开交付
- 什么属于最小治理文件
- 页面从哪里来、为什么会出现在这里

<p align="center">
  <img src="./assets/readme-governance-panel.webp" alt="Hermes Agent 中文站项目信息与治理：治理与来源、仓库基础信息" width="100%">
</p>

如果你关心这个仓库怎么组织、哪些内容应该公开保留、页面从哪里来：
- [治理说明](./governance/README.md)
- [仓库保留原则](./governance/repo-policy.md)
- [仓库结构](./governance/repo-structure.md)
- [内容合同](./governance/content-contract.md)
- [页面来源映射](./governance/page-source-map.md)
- [方案包映射](./governance/packs-map.md)
- [发布自检](./governance/publishing-checklist.md)

### 这一层适合谁看

- **普通读者**：不用先看这一层，直接进 docs
- **维护者 / 协作者**：先看 governance，再继续改 README / docs / assets
- **想判断页面出处的人**：直接看来源映射

## 📦 仓库里主要有什么

- `README.md`：仓库首页入口
- `docs/`：公开文档正文
- `governance/`：外部仓最小治理层（结构、保留规则、来源映射）
- `packs/`：现成方案相关的可下载资源与工作流包
- `assets/`：README 和文档使用的图片资源


## 🚀 如果你准备继续往下走

- 想开始：看 [01-从这开始](./docs/01-从这开始/总览.md)
- 想直接拿方案：看 [02-现成方案](./docs/02-现成方案/01-总览.md)
- 想解决国内使用问题：看 [03-国内落地](./docs/03-国内落地/01-总览.md)
- 想处理迁移：看 [04-从OpenClaw过来](./docs/04-从OpenClaw过来/01-总览.md)
- 想查问题：看 [05-遇到问题](./docs/05-遇到问题/01-总览.md)
- 想查参考：看 [06-reference](./docs/06-reference/01-总览.md)

## 🔗 页尾导航

### 读者入口

- [文档总览](./docs/00-文档总览.md)：从全站结构快速定位页面
- [01-从这开始](./docs/01-从这开始/总览.md)：第一次安装、跑通、上手
- [02-现成方案](./docs/02-现成方案/01-总览.md)：直接拿可复用工作流
- [03-国内落地](./docs/03-国内落地/01-总览.md)：处理国内模型、部署与入口
- [04-从OpenClaw过来](./docs/04-从OpenClaw过来/01-总览.md)：判断共存、迁移或继续使用
- [05-遇到问题](./docs/05-遇到问题/01-总览.md)：按问题类型排障
- [06-reference](./docs/06-reference/01-总览.md)：查命令、配置、工具与 Skills

### 维护者入口

- [治理说明](./governance/README.md)：公开治理层的阅读入口
- [仓库结构](./governance/repo-structure.md)：当前目录与资源说明
- [内容合同](./governance/content-contract.md)：内容仓与独立站之间的消费约定
- [页面来源映射](./governance/page-source-map.md)：页面来源与公开路径对应关系
- [方案包映射](./governance/packs-map.md)：docs 与 packs 的对应关系
- [发布自检](./governance/publishing-checklist.md)：发布前检查清单

---

如果你现在还没决定先点哪一个，默认从 [01-从这开始](./docs/01-从这开始/总览.md) 进入。
