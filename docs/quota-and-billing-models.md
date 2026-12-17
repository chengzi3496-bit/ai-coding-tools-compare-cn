# 四款编程工具的额度、账单与权限

公开页取数于 2026-12-17 10:39–10:40（北京时间）。先看账号、工作区和认证方式，再查模型、重置时间和余额。**看到限额提示时，先暂停自动任务，确认哪一笔费用会落到谁的账上。** 未获预算批准、余额不足或下笔费用无法限定时，等重置或转人工。

## Grok Build（原 Cursor）

| [新个人订阅](https://grok.com/pricing) | [存量个人订阅](https://docs.grok.com/build/agents-window/account/pricing/legacy-cursor-plans) |
|---|---|
| Grok 与 Build 共享内含模型周池。以 Plus 为基准，Premium、Super、Ultra 分别为 4、15、50 倍 | 常规 Pro、Pro+、Ultra 按账期每月重置，自有模型和其他模型分两个池。更早按请求计费的计划另查对应 Max 规则 |
| Free 和 Plus 不提供第三方模型。Premium 起，第三方从首个请求按 API 表价扣预付余额，内含模型超量也可用余额 | 用完对应池后，可选按用量月末后付，检查按需支出上限。旧 Start 仅印度，另有限制 |

按[模型与计费说明](https://docs.grok.com/build/agents-window/models-and-pricing)进 Grok Dashboard → Usage，查看模型明细和周池。另查预付余额、自动充值与月度额外用量上限。旧档先核对账期及迁移提示，转新计划不可逆。团队另查席位和适用的 Grok Build Token Rate，勿套个人单价。

## Claude Code

1. **查认证**。在 Claude Code 会话内运行 `/status`。若设置了 `ANTHROPIC_API_KEY`，可能优先走 API，另查 Console 用量和付款设置。只确认变量是否存在，别把值贴进日志。希望用订阅时，先按[登录与限额说明](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan)排除密钥认证，再登录目标账号。
2. **查周期**。[Claude 订阅](https://claude.com/pricing)与 Code 共享用量，Pro、Max 同时看五小时会话和周限，已验证 Ultra 免五小时限制，仍有周限。Max、Ultra 的 Fable 另有每周上限，最多为周额度的 50%。Pro 用 Fable 需 usage credits。Max、Ultra 每月赠送的 100、200 美元 API 额度不能用于 Claude Code 或替代 usage credits。
3. **查实际版本**。按[模型配置](https://code.claude.com/docs/en/model-config)，Opus 5.5 至少用 v2.1.280，Sonnet 5.5 至少 v2.1.284，Haiku 5.5 建议 v2.1.293 以上。Fable 5.2 至少 v2.1.321，通常用 `/model fable`，Claude apps gateway 下显式用 `/model claude-fable-5-2`。别名随供应商和管理员配置变化。查 `/model` 中的完整版本、灰色禁用原因、用量授权及实际回退记录。
4. **控费**。在 Claude 设置的 Usage 查看额外用量和充值设置。若看到“Requires usage credits”，先核对批准金额，注意选择可能保留至后续会话。按[成本指南](https://code.claude.com/docs/en/costs)，换任务时可用 `/clear`，长任务按需 `/compact`。两者都不能重置订阅额度。

## OpenAI Codex

- 按[定价页](https://learn.chatgpt.com/docs/pricing)，ChatGPT Plus 标准速度本地 GPT-6.3 Astra 每五小时约 18–150 条，仅作估算。云任务可能消耗更多。CLI 运行 `/status`，或打开 Usage 查看重置时间、余额和模型。API 密钥方式另查 API 账单，不含 GitHub 云审查等云功能。
- [共享限额与积分表](https://help.openai.com/en/articles/12642688-chatgpt-rate-card-for-plus-pro-and-business)显示，ChatGPT 与 Codex 共享用量正在向 Plus 推出。共享时 Plus 同时受五小时和周限，Pro 看周限。仍分开计量的 Plus 看账号提示。符合条件的自助 Business 中，Standard 看五小时及周限，Premium 看周限，超额受工作区余额和支出限制约束。
- 标准 Astra 每百万输入、缓存读、输出分别为 200、10、1,000 **积分**。这是消耗率。购入数量和最低金额看结账页，部分账号能自定数量。购买积分通常 12 个月到期，在日本于 2026-11-13 之后购买的为 180 天。促销积分另查条款。到限可等待，确需加购再按[预算示例](cost-scenarios-2026.md)记录实际报价。

## Devin Desktop（原 Windsurf）

- [迁移说明](https://docs.devin.ai/desktop/accounts/quota)记录 2026 年 3 月自助计划从旧点数转向配额。旧 Pro 保留每月 15 美元，采用新配额。旧企业合同须单查。
- 以[现价页 FAQ](https://devin.ai/pricing)逐档为准。Pro 每日和每周重置，Max 每周重置。超量可用按需余额，按 API 价扣。Teams 无逐人内含额度，每月 80 美元进入共享余额，额外充值由管理员控制。
- 从状态栏进入 Plan Info，或到 [Settings → Usage & limits](https://docs.devin.ai/desktop/accounts/usage) 核对用量、剩余配额与按需余额。按[模型选择器](https://docs.devin.ai/desktop/models)核对版本和速度，Fable 5.2 需付费、非试用并已开放，Fast 价格为标准的两倍。

### 关联 ChatGPT 后，哪边扣费？

按 [Devin 关联说明](https://docs.devin.ai/admin/billing/chatgpt)，自助 Pro、Max、Teams 用户可在 Settings → Connections 逐人关联 ChatGPT Go、Plus、Pro 或管理员允许的 Business。**Use your ChatGPT plan 开关对 Cloud、Desktop 和 CLI 同时生效**，共享会话中只有所有者能改。关联成功不能证明选择器已有 GPT-6.3 Astra。

- **启用前**，核对 ChatGPT 和 Devin 各自剩余额度、Devin 按需余额，以及 [Teams 的自动充值和成员用量上限](https://devin.ai/pricing)。请管理员按预算限制成员用量，未经批准不要开启自动充值。若不允许回退到 Devin 扣费且无法限制支出，先暂停这类任务。关闭共享会改用 Devin 计费，无法止付。
- **共享生效时**，只有本人拥有的会话中符合条件的 GPT 请求由本人关联的 ChatGPT 计划支付，不重复扣 Devin。Fast、Priority 变体、非 GPT 模型、云机器时间、代码扫描和非本人所有的会话仍消耗 Devin 配额或按需余额。
- **Desktop 和 CLI** 若无法使用 ChatGPT 计划，会自动重试同一请求，先扣 Devin 可用配额，再扣按需余额，并显示提示。两边都无法支付时请求失败。授权过期或撤销后，重新关联前 GPT 请求也会计入 Devin。
- **Cloud** 即使由 ChatGPT 支付模型费用，启动仍需 Devin 配额或按需余额。若会话因 ChatGPT 到限而暂停，可等额度恢复后继续。只有界面允许且获批时，才关闭共享改用 Devin 续跑。
- **到限或收到回退提示后**，先暂停后续请求和自动任务。在 Devin 的 Settings → Usage & limits 核对配额和余额，再通过 Manage usage 打开 ChatGPT 对账。确认实际扣费方、剩余预算及授权后再恢复。

## 组织数据与执行权限

先确认[支持地区和组织资格](../README.md#资格核对)。逐项记录批准人、允许的仓库与分支、模型接收方、处理地域、保留期限、训练选择、费用上限及撤权日期。禁用未审核的插件和外部连接。执行前在隔离目录移除凭证、个人信息、客户数据和内部路径，限制网络、文件挂载与命令。只开放必要的写权限，合并、推送和部署保留人工审批。

| 服务 | 管理员应检查的例外 |
|---|---|
| [Grok Build 数据治理](https://docs.grok.com/build/agents-window/enterprise/privacy-and-data-governance) | 云代理需要存储代码。自带密钥另核协议。Enterprise 或启用 Privacy Mode 时，Fable 需先批准保留输入和输出以供安全审查，团队批准影响全队，可再限用户组。触发安全防护时可能转由 Opus 处理 |
| [Claude Code 数据使用](https://code.claude.com/docs/en/data-usage) | 个人档核对模型改进选项。商业条款下默认不以代码和提示训练生成模型，主动提供数据等例外另查。零留存要求可能限制 Fable |
| [OpenAI 企业隐私](https://openai.com/enterprise-privacy/) | 商业数据默认不用于训练，主动分享另计。核对组织实际留存权限和云任务范围。依[执行权限文档](https://learn.chatgpt.com/docs/agent-approvals-security)可先用 `sandbox_mode = "read-only"` 和 `approval_policy = "on-request"`，沙箱内获准命令仍可运行 |
| [Cognition 平台条款第 3.3 节](https://cognition.com/legal/platform-terms-of-service) | 适用该条款时，客户数据可用于训练和改进服务，付费档可退出，Teams 由管理员操作。供应商零留存仍有安全与法律例外，另核已签合同 |

例如，在 `.claude/settings.json` 中按 [Claude 权限文档](https://code.claude.com/docs/en/permissions)合并以下规则，保留原有拒绝项。

```json
{
  "permissions": {
    "deny": ["Read(./.env)", "Read(./.env.*)"]
  }
}
```

这两条规则匹配当前目录的 `.env` 和 `.env.*`。对同一路径，Read 拒绝规则也会阻止 Edit 和 Write，包括新建文件。Write 的这项检查要求 Claude Code v2.1.228 或更高版本。NotebookEdit 不受 Read 拒绝规则约束。若要禁止所有内置编辑工具改写这些路径，在同一 deny 列表中另加 `Edit(./.env)` 和 `Edit(./.env.*)`。

Claude Code 会尽力对 Grep、Glob 等读取应用限制，也能识别部分 Shell 文件操作和重定向，但无法拦住所有脚本和子进程。对子目录另设规则，在操作系统层限制访问，真实密钥留在任务目录和进程环境之外。用无敏感值的样本分别验证读取、编辑、新建和子目录边界，未确认隔离前不接入私有仓库。

[返回主手册](../README.md) · [工具箱](https://chathds.com/tools/) · [计算器](https://chathds.com/tools/cost-calculator)请选“多平台订阅总账”，先核当前单价，旧预设仅供演算。
