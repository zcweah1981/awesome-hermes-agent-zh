# 04-智谱 GLM Coding Plan 接入 Hermes｜国内端点与 API Key 配置

要让 Hermes Agent 使用国内智谱 GLM Coding Plan，先确认 **Key 属于哪种套餐**，再指定国内编程端点。模型能回复只说明请求成功，实际扣了哪份额度还要去智谱控制台核对。

## 国内 Coding Plan 怎么配置？

1. **选对 Key。** 按[智谱快速开始](https://docs.bigmodel.cn/cn/coding-plan/quick-start)，个人用户到「个人编程套餐 → 套餐概览」，团队成员到「团队编程套餐 → 我的套餐」。新建的个人、团队和标准按量 API Key 互不通用。
2. **指定端点。** 在当前配置对应的 `.env` 中设置 `GLM_API_KEY` 和 `GLM_BASE_URL=https://open.bigmodel.cn/api/coding/paas/v4`。此地址用于国内编程套餐的 Chat Completions 协议。不要附加 `/chat/completions`，也不要将真实 Key 贴进聊天或截图。
3. **选择模型。** 重开终端会话，运行 `hermes model`，选择 `Z.AI / GLM`（`zai`）和当前套餐可用的模型。如果连接的是 VPS，请在实际运行 Agent 的服务器上操作。
4. **核对用量。** 先记下套餐余量，再启动 `hermes`，新建会话发送「只回复 OK」。检查实际使用的模型和套餐用量记录，若有延迟，等记录刷新后再判断。测试可能消耗额度。

## 连接失败先查什么？

- **401 或 403**：核对 Key 所属产品、团队席位、模型权限和当前配置。换过 Key 时，确认运行中的进程已重新加载配置。
- **404 或模型不可用**：核对协议、Base URL 和模型 ID。国内标准按量端点与编程端点相差一段 `/coding`。
- **429 或长时间等待**：先查套餐用量，再看返回的限流提示。[智谱接入工具说明](https://docs.bigmodel.cn/cn/coding-plan/tool/others)将 Hermes 列为通用 Agent，采用次级调度，高负载时可能排队或限流。详见[模型接入报错排查](/docs/issues/provider-endpoint)。

2026-12-28 按 Hermes Agent v1.1.1 源码和智谱官方文档复核，未购买套餐或进行付费联调。

## 🚀 先看主线

![智谱 GLM Coding Plan 主线图](./assets/glm-coding-hero-v1.webp)

这张图只想帮你先抓住 4 个点：
- 这是一条“单厂商深用”路线，不是统一聚合套餐页
- Hermes 已原生支持 `z.ai / GLM` provider
- 这页更适合已经决定重点看 GLM 的人
- 真正要跑通的是「订阅 / 获取 Key → 写入 `GLM_API_KEY` → `hermes model` 选 GLM → 做最小验证」

如果你现在更想先少花钱、少做选择、先验证 Hermes 能不能通，优先回看 [07-DeepSeek按量计费接口](./07-DeepSeek按量计费接口.md)。

## ✨ 这条路最适合谁

- 你已经认准 GLM / z.ai 这条产品线，想深用一家而不是继续横向比较
- 你想走 Hermes 原生 provider 路线，而不是先折腾 custom endpoint
- 你更看重单厂商的编码体验、模型能力和生态一致性
- 你愿意先做一次厂商选择，再把后面的工作流稳定下来
- 你准备长期把 GLM 放进自己的开发流程里

## 🧭 先按你的当前状态分流

| 你的当前情况 | 直接建议 |
|---|---|
| 我只想先最低门槛把 Hermes 跑起来 | 先回看 [07-DeepSeek按量计费接口](./07-DeepSeek按量计费接口.md) |
| 我已经认准 GLM / z.ai | 留在这页继续 |
| 我更想先买统一多模型入口 | 先回看 [03-腾讯云 Token Plan](<./03-%E8%85%BE%E8%AE%AF%E4%BA%91Token%20Plan.md>) |
| 我已经有稳定兼容层 | 优先看 [08-自定义兼容接口](./08-自定义兼容接口.md) |

如果你只记一句话：
- 认准 GLM 并想走 Hermes 原生 provider → 看这页
- 只是想先跑通 Hermes → 不要先在这页做单厂商深度决策

## 💰 先看它卖的是什么，再决定值不值得买

GLM Coding Plan 的判断逻辑，不是先问“有没有最低单次价格”，而是先问三件事：
- 你是不是已经愿意优先押 GLM 这家
- 你是不是想用一条原生 provider 路线接 Hermes
- 你是不是更关心单厂商编码体验，而不是多厂商统一入口

如果答案都是“是”，这页值得继续；如果还没到这一步，先回按量页或聚合套餐页通常更省决策成本。

## 🤖 它为什么值得单独看

### 1）它是单厂商深用路线，不是统一聚合页

这页的核心价值不在“同时买很多家模型”，而在：
- 先押一条 GLM 路线
- 把 Hermes、模型、工作流理解都收敛到同一家
- 减少中间兼容层和生态切换的复杂度

### 2）Hermes 已经原生支持 GLM provider

Hermes 官方 provider 文档已经明确列出：
- 环境变量：`GLM_API_KEY`
- provider：`zai`

这件事非常关键，因为它意味着：
- 不需要先把 GLM 包装成 custom endpoint
- 不需要先研究 OpenAI-compatible 中间层
- 你可以直接按 Hermes 原生 provider 路线来理解和配置

### 3）它更适合“已经决定认准一家”的阶段

这页和统一套餐页最大的不同在于：
- 统一套餐页是在帮你买一个入口
- GLM Coding Plan 更像是在帮你做“单厂商长期路线”决策

所以它不是第一站，而是“你已经想清楚要重点看 GLM”之后的页。

## 🌏 国内 Coding 与按量 API 分开配置

继续使用 `zai` / `GLM_API_KEY`。国内 Coding Plan 显式设置 `GLM_BASE_URL=https://open.bigmodel.cn/api/coding/paas/v4`，避免自动探测找到可认证的其他 endpoint 后，误以为消耗了套餐。按量 `/api/paas/v4`、国际 Z.AI 与国内 Coding 的账户/计费不同。

使用 GLM-5.3 前先核对当前套餐的模型列表。`glm-5.3-flash` 的模态和账户可用性另查官方模型页。**GLM-5.3 不支持关闭思考**，不要沿用 `reasoning: none` 或 `thinking.type: disabled`。厂商支持 `low/high/max`，Hermes 的映射以对应版本为准，先验收实际请求与报错。国内套餐价未获取可靠正文，本页不猜价格或复制国际美元套餐。

## 🧰 怎么把 GLM 接进 Hermes

这页的主线按 Hermes 原生 provider 路线来走：
- 拿到 GLM API Key
- 写入 `~/.hermes/.env`
- 在 `hermes model` 里选 `z.ai / GLM`
- 做最小验证

### 调度与团队 Key 边界

[官方接入工具页](https://docs.bigmodel.cn/cn/coding-plan/tool/others)将 Hermes 归为通用 Agent，采用次级调度与尽力交付；Coding Agent 请求享有资源优先权，高负载可能动态排队或限流。开通套餐不等于持续低延迟或吞吐保证，排障还要核对用量和厂商限流提示。

[官方快速开始](https://docs.bigmodel.cn/cn/coding-plan/quick-start)与接入页说明：个人版在“个人编程套餐 → 套餐概览”创建 Key；团队成员在“团队编程套餐 → 我的套餐”取得团队专属 Key。团队 Key 与平台其他 Key 不通用，认证成功不证明已消耗团队额度。

### Step 1. 先确认你要走的是原生 provider 路线

现在做什么：
- 先确认你不是要接自定义兼容层，而是要直接接 GLM 原生 provider

为什么做：
- 因为 Hermes 已经原生支持 GLM，这页没必要先把事情做复杂

怎么做：
- 如果你有的是 GLM 官方 API Key，就留在这页继续
- 如果你手里是第三方聚合层地址或企业网关，优先看 [08-自定义兼容接口](./08-自定义兼容接口.md)

看到什么算成功：
- 你已经明确这页讲的是 GLM 原生 provider，不是 custom endpoint

失败先查什么：
- 国内 BigModel Coding Plan 必须核对 `GLM_BASE_URL` 的国内专用端点；填写 Base URL 本身不代表第三方兼容层。只有第三方网关才转去自定义接口教程。

### Step 2. 获取 GLM API Key

现在做什么：
- 去国内 BigModel（智谱）个人或团队产品后台取得对应 API Key；不要混用国际 Z.AI 账户、订阅与端点。

为什么做：
- 因为后面的 Hermes provider 就是按 `GLM_API_KEY` 读取凭据

怎么做：
- 完成你选择的订阅 / 开通流程
- 在个人编程套餐或团队编程套餐页面创建专属 Key，避免复制标准 API 的 Key
- 保存好这把 Key

看到什么算成功：
- 你已经拿到可用的 `GLM_API_KEY`

失败先查什么：
- 是否还没真正完成开通或订阅
- 是否复制了错误字段而不是 API Key 本身

### Step 3. 把 `GLM_API_KEY` 写进 `~/.hermes/.env`

现在做什么：
- 在 Hermes 环境变量文件里写入 GLM Key

为什么做：
- 因为 Hermes 官方 provider 文档就是按这个变量读取 GLM 凭据

怎么做：
- 打开 `~/.hermes/.env`
- 将下方星号替换为自己的套餐 Key。已有同名配置时更新原行，避免重复。

```dotenv
GLM_API_KEY=***
GLM_BASE_URL=https://open.bigmodel.cn/api/coding/paas/v4
```

看到什么算成功：
- 对应 profile 的 `.env` 中已保存 `GLM_API_KEY` 和上述国内 Coding `GLM_BASE_URL`；不在截图或日志中展示真实 Key。

失败先查什么：
- 是否写错变量名
- 是否写进了别的文件而不是 `~/.hermes/.env`
- 是否复制时混入了空格、引号或残缺值

### Step 4. 用 `hermes model` 选择 `z.ai / GLM`

现在做什么：
- 在 Hermes 里把 provider 切到 GLM

为什么做：
- 只有 provider 真正切过去，后面的会话才会走 GLM

怎么做：
- 运行：

```bash
hermes model
```

- 在 provider 列表里选择 `z.ai / GLM`
- 再选择你当前要测试的 GLM 模型

官方文档截图里也能看到 Hermes 的 provider 选择入口：

![Hermes model 设置截图：选择 GLM / z.ai provider](./assets/glm-hermes-model-menu-docs.webp)

看到什么算成功：
- Hermes 已经保存 GLM 作为当前 provider
- 模型已切到你准备测试的那一档

失败先查什么：
- `GLM_API_KEY` 是否已经被 Hermes 正常读取
- 你是不是还停留在别的 provider 上
- 当前模型是否是你账号真正可用的模型

### Step 5. 先做一次最小验证

现在做什么：
- 先用一条最简单的问题证明链路可用

为什么做：
- 因为“Key 已写入”不等于“模型真的能返回结果”

怎么做：
- 启动 Hermes
- 发送「只回复 OK」，然后核对对应套餐的用量记录
- 先确认会话能正常返回，再继续跑更复杂的任务

看到什么算成功：
- Hermes 能正常进入会话
- 不再报 provider / API Key 错误
- GLM 模型能稳定返回一条回复

失败先查什么：
- Key 是否复制错误
- provider 是否没有真正切到 GLM
- 模型是否选到了当前账号不可用的那一档

### 📊 GLM Coding Plan vs DeepSeek 按量：怎么选

| 维度 | GLM Coding Plan | DeepSeek 按量计费 |
|------|----------------|------------------|
| 计费方式 | 包月订阅 | 充值按量扣费 |
| 适合谁 | 已认准 GLM、想长期深用一家 | 想先最低门槛跑通 |
| Hermes provider | `zai`（原生支持） | `deepseek`（原生支持） |
| 起步成本 | 需要开通订阅 | 按账户规则充值后使用 |
| 最短接入步骤 | 开通 → 拿 Key → `hermes model` | 充值 → 拿 Key → `hermes model` |

> 如果你还没决定用哪家模型，先走 [DeepSeek 按量计费接口](./07-DeepSeek按量计费接口.md) 跑通；跑通后再决定要不要切到 GLM Coding Plan 长期用。

## ❓FAQ

### 1. 这页为什么不是默认起步页？

因为这页默认你已经做了“我要重点看 GLM / z.ai”这个厂商选择。

如果你现在只是想先跑通 Hermes，按量页通常更轻。

### 2. 为什么这里不先讲 custom endpoint？

因为 Hermes 已经原生支持 GLM provider。

只有在你不是拿官方 GLM Key、而是拿第三方兼容层地址时，才更应该去看自定义兼容接口页。

### 3. 这页最核心的配置是什么？

最核心的配置需要一起核对：
- `GLM_API_KEY`：国内 BigModel 对应个人／团队产品的 Key
- `GLM_BASE_URL=https://open.bigmodel.cn/api/coding/paas/v4`：国内 Coding 专用端点
- 在 `hermes model` 里选 `z.ai / GLM`（provider ID 为 `zai`）；核对实际请求端点，不能仅凭菜单名称判断账户地区

## ⚠️ 风险点与默认建议

### 风险点
- 其实是兼容层场景，却误把自己当成原生 provider 场景
- 还没完成开通，就直接在 Hermes 里切 provider
- 一上来就折腾复杂模型，而不是先做最小验证

### 默认建议
- 如果你已经认准 GLM，再看这页最值
- 默认先走原生 provider，不要先走 custom endpoint
- 默认先完成一次最小验证，再去细化模型和工作流

## 🖥️ 桌面短配置卡

1. 先确认产品、账户地区与 Key 类型，选择 **`zai`**；国内 Coding 使用上述专用 Base URL；自动认证成功不证明计费路线。
2. 打开 **Settings → Model** 设置当前 profile 默认模型，填精确 ID **`glm-5.3`**。聊天输入框的模型选择只用于当前聊天，不能用它代替默认模型验收；首次选择及持久化行为以对应版本为准。
3. 若菜单没有模型，使用手动 ID 入口；空目录行为有版本差异，见[桌面教程](/docs/start/personalize/desktop-app)。远端连接时核对服务实际运行的 profile 和凭据位置。
4. 自行发送一条短问答，再执行一个只读取测试文件的工具任务；核对实际 provider、模型、结果及厂商用量记录。**Test、问答和工具任务会发请求，可能收费**，点击前确认余额与套餐允许的用法。
5. 本页只完成文档与源码复核，未进行真实 API、桌面安装或国内网络测试；保存配置或显示连接成功不等于任务和计费路线验证通过。

## 📚 本次复核来源

- [国内 Coding Plan](https://docs.bigmodel.cn/cn/coding-plan/overview)
- [适用工具、协议和团队 Key](https://docs.bigmodel.cn/cn/coding-plan/tool/others)
- [Coding Plan 快速开始](https://docs.bigmodel.cn/cn/coding-plan/quick-start)
- [GLM-5.3 与思考限制](https://docs.bigmodel.cn/cn/guide/models/text/glm-5.3)
- [GLM-5.3-Flash](https://docs.bigmodel.cn/cn/guide/models/vlm/glm-5.3-flash)
- [Hermes 稳定 Provider 文档](https://github.com/NousResearch/hermes-agent/blob/v1.1.1/apps/docs/content/en/integrations/providers.md)
- [稳定凭据注册与覆盖变量](https://github.com/NousResearch/hermes-agent/blob/v1.1.1/hermes_cli/auth.py)

## ➡️ 下一步

完成后进入：
- [05-MiniMax Token Plan](<./05-MiniMax%20Token%20Plan.md>)

如果你想先回到上一阶段入口重新确认位置：
- [02-国内模型总览](./01-总览.md)

## 📎 官方依据

- https://hermes-agent.nousresearch.com/docs/integrations/providers
- https://docs.bigmodel.cn/cn/coding-plan/overview
- https://docs.bigmodel.cn/cn/coding-plan/tool/others

## 🧾 R2 官方同步记录

以下为历史核对记录，当前配置请看页首。

- source_id: `zhipu-glm`
- checked_at: `2026-09-30`
- change_type: `official-source-confirmation`
- affected_doc: `docs/03-国内落地/02-国内模型/04-智谱GLM Coding Plan.md`
- 本轮结论：已确认 GLM Coding Plan 快速开始、API Key 获取、Claude Code/通用兼容配置和 HTTP API 端点口径。
- 后续规则：涉及价格、套餐、可用模型、控制台按钮和额度限制时，仍以厂商官方页面实时显示为准，不在本文复制长期易变表格。
- 官方来源：
  - https://docs.bigmodel.cn/cn/coding-plan/quick-start
  - https://docs.bigmodel.cn/cn/guide/develop/http/introduction

---

## 🔗 模型接入关联路径

- 还没部署 Hermes：先回到[国内部署](/docs/china/deploy)确认服务器和远程环境。
- 要换国内模型：优先比较[DeepSeek](/docs/china/models/deepseek-metered-api)和[腾讯云](/docs/china/models/tencent-token-plan)。
- 使用非内置平台：看[自定义兼容接口](/docs/china/models/openai-compatible-endpoint)，再对照[模型 Provider 与自定义 endpoint 问题](/docs/issues/provider-endpoint)。
- 要查环境变量和配置项：进入[环境变量参考](/docs/reference/environment-variables)和[Profile 命令参考](/docs/reference/profile-commands)。
