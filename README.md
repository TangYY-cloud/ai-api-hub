# 🏪 AI API Hub · 国内中转站目录

国内 AI 模型 API 中转/聚合服务商汇总，由社区共同维护。

如果你在做 AI API 中转项目，欢迎来登记。

📢 **采购需求**：本人国内AI公司采购，长期收购国内外各类大模型API Token（GPT/Claude/Gemini/国产等），量大稳定。有稳定渠道的欢迎登记或直接联系。

> **核验口径**：官网 / 模型清单 / 价格表 / 可用率与延迟，四项。标 ⬜ 表示提交时未提供、不代填；标「运营方自述」的为站方说法，非本目录实测。价格与活动随时变动，一律以各服务商官网/价格页实时为准。

## 📋 已收录服务商

| 服务商 | 接入方式 | 模型覆盖 | 定价参考 | 官网 | 可用率/延迟 | 备注 |
|:------|:--------|:---------|:---------|:----|:----|:-----|
| OutRouter | API调用/套壳网关 | 200+模型（OpenAI/Claude/Gemini全覆盖） | 按量计费 | 待确认 | ⬜ 待补 | New API架构，新加坡主体 |
| 云雾API | API调用/按量计费 | 30+模型（OpenAI/Claude/Gemini/xAI等） | GPT-5.5约¥1.85/百万token | yunwu.ai | ⬜ 待补 | 全链路分销体系，有发票 |
| PoloAPI | API调用/套壳网关 | 30+模型（GPT-5.5/Claude-4/Gemini-3等） | GPT-5.5约¥1.85/百万token | poloai.top | ⬜ 待补 | 主打海外模型，中国区已关停 |
| RunAPI | API调用/按量计费 | GPT / Claude / Gemini / 图像 / 视频 / 音乐音频 API | 见官网 | runapi.ai | ⬜ 待补 | OpenAI 兼容统一入口，提供 MCP、CLI、SDK 和模型 API 文档 |
| Tokens Forge | API调用/按量计费 | GPT / Claude / Gemini / 普通路由模型 | 官方 Credit 与普通路由钱包分开计费 | tokens-forge.com | ⬜ 待补 | OpenAI 兼容接口，支持 API Key、用量账本、模型路由和 AI 研究员工作流 |
| cocodot | API调用/按量计费 | Claude / GPT / Gemini / DeepSeek（OpenAI + Anthropic 双兼容） | 按量计费，Claude / GPT / Gemini 各线挂牌价不超官网，逐型号以价格页实时标价为准 | cocodot.co | ⬜ 待补 | 支付宝直充；支持 Claude Code 直连；不降智可用开源 LLMprobe 自测（实测 87/100） |
| Key智API | API调用/按量计费（OpenAI 兼容） | DeepSeek、GPT、Claude 等（公开模型目录） | 各模型与分组的公开报价（`/api/v1/model-plaza`） | aitokey.top | ⬜ 待补 | Base URL `https://aitokey.top/v1`；新用户可申请 1 亿 DeepSeek V4.1 Flash Token（活动，以官方规则为准） |
| 小辰 AI 中转站 | API调用/按量计费（OpenAI 兼容） | 主打 GPT-6 全系列（运营方自述「不降智」）；模型广场 | ⬜ 待补 | api.208314.xyz | ⬜ 待补 | Base URL `https://api.208314.xyz/v1`；邮箱注册无邀请码，自助建 Key |
| PingCode AI | API调用 | Claude / OpenAI / Gemini / Grok / DeepSeek / Kimi / Z.ai（官网列出） | pingcode.ai/pricing | pingcode.ai | ⬜ 待补 | 据官网公开页面整理，运营方未声称独立实测 |
| YisamaAPI | API调用/按量计费（OpenAI 兼容） | OpenAI / Anthropic / Google 等，含文本、图像、视频 | api.yisama.asia/pricing | api.yisama.asia | ⬜ 待补 | 注册赠 $1 站内额度、每日签到可领（活动，以站方规则为准） |
| Tapix AI | API调用/按量计费（OpenAI 兼容） | 119 个：GPT / Claude / Gemini / DeepSeek / Qwen / Llama / Mistral / GLM / Kimi / Grok，另含图像与语音 | 每百万 token 逐模型公开；`/price-index` 官方价与售价并排（中位折扣 30%，运营方自述） | tapixai.com | ⬜ 待补 | $1 起充、无月费不订阅；流式 / 工具调用 / reasoning 走通；失败请求不计费；可作 new-api / one-api 上游 |
| 千流 API | API调用/预充值按量计费 | DeepSeek / GPT / Claude / Gemini（2026-12-12 公开目录列 286 个模型） | plusapi.cn/pricing（含 DeepSeek V4.1 Flash 两组试算） | plusapi.cn | ⚠️ 有公开探针 `/api/uptime/status`：覆盖 Self-Deployed-2、未见 Self-Deployed-1（运营方原话：不能确认当前交付能力） | 各分组令牌可用型号不同 |
| 北洛API | API调用（OpenAI 兼容） | GPT / Claude / Gemini / Grok / DeepSeek / GLM | 人民币公开价目（`/api/provider/pricing`） | beiluoxi.xyz | ⬜ 待补 | Base URL `https://beiluoxi.xyz/v1`；支持图像生成与用量查询 |
| 超稳API / Stable API | API调用/按量付费 | 300+ 模型（定价页展示，含文本、图像、音视频） | apiniuma.com/pricing | apiniuma.com | ⬜ 待补 | 额度不过期；Base URL `https://apiniuma.com/v1` |
| Code By AI | API调用/按量预付（Anthropic Messages、OpenAI Responses、Chat Completions、Gemini 四协议同 Key） | Claude / GPT·Codex / Gemini 约 21 个，另 GPT Image 2.5 | 按 token 预付；官网标称平均约官方价 13%（运营方自述），充值满额 3%–15% 折扣 | codebyai.net | ⬜ 待补 | 主体 Fomalhaut Labs / Alpha Fomalhaut Pte Ltd（新加坡）；Stripe 支付 |
| CodeI Lab | API调用/套餐预付（OpenAI Responses、Chat Completions + Anthropic Messages） | GPT-6 / GPT-5.6 系列；⚠️ Claude 模型名映射到对应 GPT 档位 | 试用 $3/周、Plus $9.90/月、Pro $39.90/月、Ultra $99.90/月 | codeilab.com | ⬜ 待补 | 主体 Fomalhaut Labs（新加坡）；面向编码 Agent |
| COCO API | API调用/按量计费 | 已启用 122 个：Claude 全系、GPT·Codex、Gemini、DeepSeek/Qwen/GLM、Grok、Kimi，另有图像/视频/语音 | 1:1 按量计费（`quota_per_unit=500000`，即 $1 = 500000 额度）；另有 0 倍率「公益组」 | cocoapi.top | ⬜ 待补 | NewAPI 架构，兼容 OpenAI 与 Claude Messages 协议；每日签到可领额度（以 `/api/status` 实时为准，核验 2026-10-27） |
| MomAPI（老妈 API） | API调用（OpenAI 兼容） | GPT 与 GPT Image 相关型号 | momapi.link/pricing | momapi.link | ⬜ 待补 | 第三方服务，非 OpenAI 官方；联系 support@momapi.link |
| LinkAGI | API调用，人民币按量计费 | GPT / Claude / Gemini / Grok / DeepSeek / GLM | api.linktoagi.com/pricing；GPT 分组系数 Sale 0.15 / Plus 0.18 / Pro 0.25（站内计费系数，非官价折扣） | api.linktoagi.com | ⬜ 待补 | 可按项目建独立 API Key，控制台核对每次调用的 Token 与实扣 |
| MiniMax 直供推理中转 | API调用/按量计费（OpenAI + Anthropic 双协议） | 6 个 MiniMax 文本推理模型：M2.7 / M2.5 / M2.7-highspeed / M2.5-highspeed / M3 / M3.1-Flash | 官方 list 的 0.30x–0.45x（官方价 2026-12-17 核对）；machine-readable: relay.xawd.my.id/pricing.json | relay.xawd.my.id | ✅ 6/6 = 100%（2026-12-17 自测，MiniMax-M3，延迟 1.88–2.80s） | 自营 300+ MiniMax Code 账号池直连官方通道；按 token 预付、无月费；每买家独立 key + 独立账号切片，可作 new-api / one-api 上游渠道；运营方自述（供给方自行登记） |

## 📝 登记你的项目

提 Issue 或直接提交 PR，按以下格式：

```
服务商名称：
官网/入口：
接入方式（API调用/订阅/混合）：
模型覆盖（支持哪些厂商/大约数量）：
定价参考：
一句话介绍：
```

> 💡 你也可以直接 Fork 这个仓库，编辑 README 加上自己的信息，然后提交 PR。
>
> 想快一点收录？把 **可用率/延迟** 也带上（不必精确统计，自己实测的样本即可）。

## 🔄 更新记录

- **2026-12-15**：收录 13 家（Key智API、小辰 AI、PingCode AI、YisamaAPI、Tapix AI、千流 API、北洛API、超稳API、Code By AI、CodeI Lab、COCO API、MomAPI、LinkAGI）；合并 cocodot 价格表述更新（#8）；补「可用率/延迟」一列并全部标注待补。
- **2026-09-30**：cocodot 更新价格表述（PR #8）。
- **2026-06-15**：仓库建立，首批收录 6 家。

## 🔄 更新说明

不定期更新，由 contributors 共同维护。信息准确性以各服务商官网为准。

## ⭐ 支持这个项目

如果你觉得有用，点个 Star 🌟 让更多人看到。

---

*Made with ❤️ by Tyy 
