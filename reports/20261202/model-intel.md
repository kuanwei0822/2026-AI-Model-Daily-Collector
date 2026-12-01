# 每日模型情報 — 2026-12-02
> 涵蓋範圍：2026-12-01 ~ 2026-12-02

## TL;DR
- AWS re:Invent（12/1）發布 Amazon 首個自研 open-weight 模型 **Ergo**，主打 software engineering / agentic workflow，Bedrock 上 GA，$1 / $3 per 1M tokens（input / output），>400 output tok/s；參數量據二手報導為 1.1T 總參數 / 55B active。
- Google Gemini API（第三方彙整，官方 changelog 本次未能直接讀取）：自 12/1 起 `gemini-2.5-pro` / `gemini-2.5-flash` 請求被改導至新模型，且 Gemini 4 Argon / Carbon 優惠價結束、價格翻倍。
- Mistral 釋出 open-weight 多模態 embedding 模型 **Clipstral**（1.2B，Apache 2.0，public preview）。

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Google | Gemini 2.5 Pro / Flash 請求改導（12/1 起） | 依第三方彙整：`gemini-2.5-pro` 改由 `gemini-3.8-flash` 回應、`gemini-2.5-flash` 改由 `gemini-3.5-flash-lite` 回應；舊 model string 仍回 200，計費依實際回應模型。伴隨 breaking changes：function calling / thought_signature 驗證、`thinking_level` 取代 `thinking_budget`、部分 sampling 參數與 prefill model turn 移除。**官方 changelog 本次未能直接確認，請以官方頁面為準** | https://dev.to/hiroki-ii-ai/ai-daily-digest-december-1-2026-anthropic-hits-the-brakes-openai-proposes-a-superintelligence-3oj4 ；官方：https://ai.google.dev/gemini-api/docs/changelog |
| Google | Gemini 4 Argon / Carbon 調價（12/1 生效） | 依第三方彙整：優惠價 11/30 結束，12/1 起為 $4 input / $20 output per 1M tokens（原 $2 / $10）；Neon 為 $3 / $15，反而比 Carbon 便宜。**未經官方頁面確認** | https://dev.to/hiroki-ii-ai/ai-daily-digest-december-1-2026-anthropic-hits-the-brakes-openai-proposes-a-superintelligence-3oj4 |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| Amazon Ergo | 1.1T 總參數 / 55B active（二手報導，推測為 MoE）/ 授權未公布 / context 未公布 | 12/1 re:Invent 發布，官方定位為「frontier open weight model for software engineering and agentic workflows」；權重開放可自架或用 SageMaker AI 客製；Bedrock 上 >400 output tok/s、$1 / $3 per 1M tokens；Turbo mode（2,200 tok/s）limited preview。官方稱在 DeepSWE、AutomationBench-AA、Terminal-Bench Science 0.1 表現強，對比 Kimi K3.1 Pro 快 50%、便宜 10%（Amazon 自測，無具體分數） | https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ ；https://pollar.news/en/event/amazon-ergo-open-weight-model |
| Mistral Clipstral（Mistral Multimodal Embed） | 1.2B / Apache 2.0 / 約 1,000 tokens | 12/1 發布的多模態 embedding 模型，public preview（GA 前功能與價格可能變動），可 on-prem、VPC 或透過 Mistral API 使用；Hugging Face 連結未見 | https://dataconomy.com/2026/12/01/mistral-unveils-open-weight-clipstral-multimodal-embedding/ |

## 自架推論生態
- 無重大更新（vLLM 最新 release 仍為 v0.33.0，發布於 11/2，不在本次範圍）

## Benchmark 與排行榜
- 無重大更新（LMArena 最近一筆 changelog 為 11/30 的影像 / 影片排行榜新增，不在本次範圍）

## 雲端平台上架
- **AWS Bedrock**：Amazon Ergo 於 12/1 在 Bedrock GA；同時發布 Bedrock smart routing（跨 Anthropic / OpenAI 模型家族，shadow mode 可用）與 Bedrock Gateway（limited preview）。來源：https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/
- **AWS Bedrock（未證實）**：二手報導稱 OpenAI GPT-6 Cyber 於 12/1 經 Daybreak 計畫開放給符合資格的 Bedrock 客戶；AWS 官方 re:Invent blog 未提及，OpenAI / AWS 官方 Daybreak 頁面僅記載 8 月上架的 GPT-5.6 Cyber / GPT-5.6 Sol。來源：https://pollar.news/en/event/amazon-ergo-open-weight-model
- Azure AI Foundry、Google Vertex AI：無重大更新

## 對我的影響（自架 vLLM / 企業部署觀點）
- Ergo 是新的大型 open-weight agentic coding 候選，但 1.1T / 55B active 對自架 GPU 需求高，且授權、context 長度、權重下載位置與 vLLM 支援狀態都尚未確認；建議等官方 model card 與 vLLM 支援再評估。
- 若有服務仍呼叫 `gemini-2.5-pro` / `gemini-2.5-flash`，回應模型、計費與參數行為可能已改變（`thinking_budget` 等），應立即檢查並改寫成明確的新 model string。
- Clipstral（1.2B、Apache 2.0）體積小、授權寬鬆，可評估作為自架 RAG 的多模態 embedding 選項；注意仍為 preview 且 context 僅約 1K tokens。

```json
{"date":"2026-12-02","range":{"from":"2026-12-01","to":"2026-12-02"},"items":[{"category":"open","vendor":"Amazon","title":"Amazon Ergo open-weight model released (1.1T total / 55B active, agentic coding)","url":"https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/","importance":"high"},{"category":"closed","vendor":"Google","title":"gemini-2.5-pro / gemini-2.5-flash requests rerouted to newer models with breaking changes (unverified against official changelog)","url":"https://dev.to/hiroki-ii-ai/ai-daily-digest-december-1-2026-anthropic-hits-the-brakes-openai-proposes-a-superintelligence-3oj4","importance":"high"},{"category":"closed","vendor":"Google","title":"Gemini 4 Argon / Carbon introductory pricing ends; $4/$20 per 1M tokens from Dec 1 (unverified)","url":"https://dev.to/hiroki-ii-ai/ai-daily-digest-december-1-2026-anthropic-hits-the-brakes-openai-proposes-a-superintelligence-3oj4","importance":"medium"},{"category":"open","vendor":"Mistral","title":"Clipstral open-weight multimodal embedding model (1.2B, Apache 2.0, preview)","url":"https://dataconomy.com/2026/12/01/mistral-unveils-open-weight-clipstral-multimodal-embedding/","importance":"medium"},{"category":"cloud","vendor":"AWS","title":"Amazon Ergo GA on Bedrock; Bedrock smart routing and Bedrock Gateway preview","url":"https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/","importance":"medium"},{"category":"cloud","vendor":"OpenAI","title":"GPT-6 Cyber reportedly opened to eligible Bedrock customers (unverified)","url":"https://pollar.news/en/event/amazon-ergo-open-weight-model","importance":"low"}]}
```
