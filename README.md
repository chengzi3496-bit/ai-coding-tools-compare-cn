# 2026 AI 编程工具对比｜Grok Build（原 Cursor）、Claude Code、OpenAI Codex、Devin Desktop（原 Windsurf）

先确定代码能交给谁处理，再选编辑器、终端或云任务。**如果必须使用 GPT-6.3 Astra，别按 ChatGPT Go 的价格做预算。如果希望在新版 Grok Build 里用 Claude，除了月费，还要算第三方模型用量。**

公开资料取数于 2026-12-17 10:39–10:40（北京时间）。下列网页月付标价均为美元，未计税、地区差价及加购。本文没有登录账号试用，也没有对四款工具做性能排名。

[资格核对](#资格核对) · [四款工具](#四款工具) · [选型决策树](#选型决策树) · [五款模型](#五款模型) · [月度预算](#月度预算) · [常见问题](#常见问题) · [专题与工具箱](#专题与工具箱)

## 资格核对

1. **地区和主体**。中国大陆未列入 [OpenAI 的 ChatGPT 与 API 支持名单](https://help.openai.com/en/articles/7947663-chatgpt-and-openai-api-supported-countries-and-territories)或 [Anthropic 支持地区](https://www.anthropic.com/legal/supported-regions)。前者提示名单外访问或提供访问可能导致停权。后者覆盖 Claude Code、API、云平台及授权经销，还要检查人员所在地、实体注册地、总部和直接或间接多数持有或控制关系。
2. **第三方入口**。[Grok Build](https://docs.grok.com/build/agents-window/help/security-and-privacy/regions) 会按供应商地区限制隐藏模型，旧 Start 仅限印度。[Cognition 条款](https://cognition.com/legal/platform-terms-of-service)含出口与制裁限制。两款 IDE 在中国大陆的购买和使用资格均未核实。逐项核对产品、模型、付款资格及组织政策，不能凭网页可达、账号年限或卡种推定获准。
3. **组织授权**。核对仓库范围、云端执行、第三方处理、留存和训练设置。即使从本机终端发起，提示与代码也可能离开设备。任何一项不清楚，先停用相关入口，交给管理员确认。见[权限与数据清单](docs/quota-and-billing-models.md)。

## 四款工具

旧名可对照 [Grok Build 产品页](https://grok.com/product/build)和 [Devin Desktop 3.0.12 更新记录](https://docs.devin.ai/desktop/changelog)。查历史账单时保留原套餐名。

| 工具与任务 | 新购月费 | 旧档或限制 | 怎么核对模型 |
|---|---|---|---|
| [Grok Build](https://grok.com/product/build) · 编辑器、终端、云代理及审查 | [Free 0、Plus 8、Premium 30、Super 100、Ultra 200](https://grok.com/pricing) | [旧 Cursor](https://docs.grok.com/build/agents-window/account/pricing/legacy-cursor-plans) Pro 20、Pro+ 60、Ultra 200，切换后不能切回 | [模型表](https://docs.grok.com/build/agents-window/models-and-pricing)列出下方五款。新个人档 Premium 起，第三方模型从第一笔请求扣预付余额。Fable 另查留存许可 |
| [Claude Code](https://code.claude.com/docs/en/overview) · 在终端或 IDE 修改文件、按权限跑测试，也有桌面和云入口 | [Pro 20、Max 100、Ultra 200](https://claude.com/pricing)，Pro 年付 200 | Max 五小时及周额度均为 Pro 的 5 倍，Ultra 周额度为 10 倍。旧称 Max 20x 不能用于新购 | [用 `/model` 确认版本](https://code.claude.com/docs/en/model-config)。常规直连默认 Opus 5.5，可选 Sonnet、Haiku。Fable 5.2 需显式选择，Pro 需另付 usage credits |
| [OpenAI Codex](https://learn.chatgpt.com/docs/pricing) · 桌面、网页、CLI、IDE、云任务及自动审查按档提供 | Free 0、Go 8、Plus 20、Pro 100 / 200 / 500 | Free 和 Go 定价页仅列桌面端标准速度 GPT-6 Luna，分批开放 | Plus 和 Pro 列有 [GPT-6.3 Astra](https://learn.chatgpt.com/docs/models)，在模型选择器复核。用 API 密钥时按密钥权限和 API 价计费 |
| [Devin Desktop](https://devin.ai/desktop) · Tab 补全、行内编辑、代理管理及云委派 | [Free 0、Pro 20、Max 200](https://devin.ai/pricing) | [旧 Pro 15 保价](https://docs.devin.ai/desktop/accounts/quota)，已改配额制。Teams 每月 80 为团队共享按需余额，最多 100 人 | [模型表](https://docs.devin.ai/desktop/models)列有 Opus、Sonnet、Haiku 5.5。Fable 5.2 限已开放的付费非试用计划。表标注截至 11 月 9 日，GPT-6.3 Astra 待核，查 Desktop 选择器 |

## 选型决策树

```mermaid
flowchart TD
    A{"地区、付款与组织数据许可都通过？"} -->|否或不明| S["暂停，核对资格或改由人工处理"]
    A -->|是| B{"执行环境"}
    B -->|本地| C{"主要需求"}
    B -->|获准云端| D["按档核对四款工具的云任务与仓库权限"]
    C -->|补全和行内编辑| E["比较 Grok Build 与 Devin Desktop"]
    C -->|委派修改和测试| F["比较 Claude Code 与 Codex"]
    D --> G{"要在同一工具调用第三方模型？"}
    E --> G
    F --> G
    G -->|是| H["核对两款 IDE 的指定版本、留存许可和额外费用"]
    G -->|否| I["核对候选工具的模型和账号额度"]
    H --> J{"模型可用且含税和增购的总额在上限内？"}
    I --> J
    J -->|否或未知| S
    J -->|是| K["用同一脱敏任务试跑，人工复核后决定"]
```

只缺额度时，先比较等重置与同账号加购。需要独立评审时，再为第二家服务分别检查授权和预算。

## 五款模型

模型 ID 用于确认调用版本。工具套餐决定入口和额度，两者分开核对。下表按**标准文本 API 每百万 token 的美元价**列出，最后一列假设无缓存输入 100,000、输出 10,000。上下文和输出均为 API 上限，客户端可能收紧。

| 模型与 API ID | 上下文 / 最大输出 | 输入 / 缓存读 / 输出 | 示例费用（美元） |
|---|---:|---:|---:|
| GPT-6.3 Astra · `gpt-6.3-astra` | 1,050,000 / 128,000 | 8 / 0.40 / 40 | 1.20 |
| Claude Fable 5.2 · `claude-fable-5-2` | 1M / 128K | 8 / 0.20 / 40 | 1.20 |
| Claude Opus 5.5 · `claude-opus-5-5` | 1M / 128K | 4 / 0.20 / 20 | 0.60 |
| Claude Sonnet 5.5 · `claude-sonnet-5-5` | 1M / 128K | 2 / 0.10 / 10 | 0.30 |
| Claude Haiku 5.5 · `claude-haiku-5-5` | 1M / 128K | 0.10 / 0.01 / 0.50 | 0.015 |

- [OpenAI Astra 规格](https://developers.openai.com/api/docs/models/gpt-6.3-astra)规定最多输入 922,000。输入超过 272,000 时，整次按 16 / 0.80 / 60 计。High 是推理强度。同一上下文档 Fast 为标准价的两倍，不支持 Ultrafast。Responses API 可直接收音频，视频理解需工具。
- [Claude 规格](https://platform.claude.com/docs/en/models/overview)与[费率](https://platform.claude.com/docs/en/about-claude/pricing)中，Haiku 提示超过 100,000 时改为 0.50 / 0.05 / 2.50。按任务可先用 Haiku 验证分类、Sonnet 验证交互编辑、Opus 验证长任务，再用 Fable 对照难题。Astra 可在 Codex 下用相同验收标准对照。
- 示例费用为输入价 × 0.1 + 输出价 × 0.01，未计缓存写入、批处理、加速及工具费。相同源码的分词量可能不同。价格不能证明通过率或响应速度。

## 月度预算

按假设汇率 7.25、手续费 3.5%、加购和税均为零，月付连续订阅。详见[月、季、年复算表](docs/cost-scenarios-2026.md)。

| 场景 | 每月美元算式 | 每月人民币 |
|---|---:|---:|
| 桌面轻任务 Go / 需要 Astra 的 Plus | 8 / 20 | 60.03 / 150.08 |
| 旧 Cursor Pro / 新 Grok Premium，各搭配 ChatGPT Plus | (20 + 20) 或 (30 + 20) | 300.15 / 375.19 |
| Claude Max 搭配旧 Cursor Pro / 新 Grok Premium | (100 + 20) 或 (100 + 30) | 900.45 / 975.49 |
| 五人 Claude Team Standard 月付 | 5 × 25 | 937.97 |

## 常见问题

**只有 20 美元月费，怎么选？** 先看验收任务。Tab 与行内编辑可先核 Devin Free，需云代理再查 Pro。终端任务指定 Opus 5.5 可查 Claude Pro，指定 Astra 查 ChatGPT Plus。若 20 美元是含税硬上限，结账前还要核对税和自动加购。

**已有旧 Cursor Pro，还要加订吗？** 查过去一个账期第三方模型池的消耗，把超额费用与独立订阅对照。先验证第二工具能否减少人工返工，再决定是否保留。独立订阅不会抵扣 Grok Build 的第三方调用费。

**团队能共用一个登录吗？** 建议每人独立身份，按角色授权，离职时撤销访问。共享凭证会妨碍追踪操作和控制源码访问。需要统一权限与账单时，单独核对组织席位。

## 专题与工具箱

- [额度、认证、超额与数据保护](docs/quota-and-billing-models.md)
- [按月付单价估算四类订阅预算](docs/cost-scenarios-2026.md)
- [三种待验证的工作流示例](docs/workflow-combinations.md)

### 免费在线工具（零登录，浏览器本地运行，不上传数据）

- [免费 AI 开发者实用工具箱总览](https://chathds.com/tools/?ref=gh-ai-coding-compare)
- [Token 实时字数与算费器](https://chathds.com/tools/token-counter?ref=gh-ai-coding-compare)：基于 MIT `gpt-tokenizer` 在浏览器本地计算 Token 数与各模型调用费用，文本不离开本机。
- [Claude / ChatGPT 网络环境与防封风险自检器](https://chathds.com/tools/env-check?ref=gh-ai-coding-compare)：3 秒 5 项并发体检（出口、时区、语言一致性），不记录原始 IP。
- [四大 AI 厂商实时状态监控面板](https://chathds.com/status/?ref=gh-ai-coding-compare)：OpenAI / Anthropic / Gemini / Cursor 实时状态与延迟。
- [30 项报错急救索引](https://chathds.com/fix/?ref=gh-ai-coding-compare)

[工具箱](https://chathds.com/tools/?ref=gh-ai-coding-compare)中的[成本计算器](https://chathds.com/tools/cost-calculator?ref=gh-ai-coding-compare)需切换到"多平台订阅总账"。Cursor Pro、Claude Max 20x 等旧标签和回本线模型预设可能过时，先核价，无法修改的项目另算。[报错速查器](https://chathds.com/tools/error-checker?ref=gh-ai-coding-compare)和[账号自检表](https://chathds.com/tools/anti-ban-checklist?ref=gh-ai-coding-compare)只供排查。85 分是商店建议，不能保证账号状态或替代官方资格判断。

[橙子杂货铺](https://chathds.com/) · [MIT 许可证](LICENSE)
