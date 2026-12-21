# 每日模型情報 — 2026-12-22
> 涵蓋範圍：2026-12-21 ~ 2026-12-22

## TL;DR
- Anthropic 於 12/21 發布 Claude Opus 5.6 與 Sonnet 5.6，價格與前代相同（Opus $4/$20、Sonnet $2/$10 per 1M tokens），同步上架 AWS、Google Cloud、Microsoft Foundry。
- OpenAI 於 12/21 推出兩個申請制模型：資安用 GPT-6.2 Cyber（亦經 Amazon Bedrock 提供）與 Voyager 計畫首個前沿研究模型 GPT-Ada。
- Anthropic 同日啟動假期用量促銷（12/21 ~ 2027/01/03），訂閱方案用量折半計算，不適用 API 與雲端平台。

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Anthropic | Claude Opus 5.6 / Sonnet 5.6 發布 | 12/21 上線；Opus 5.6 $4/$20、Sonnet 5.6 $2/$10（per 1M tokens，與前代同價）；媒體報導 Opus 5.6 model ID `claude-opus-5-6`、1M context，另有 fast mode（$8/$40）；Sonnet 5.6 成為免費方案預設模型。廠商自報 FrontierCode 57.6%（非獨立測試） | [Anthropic 公告](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)、[Neowin](https://www.neowin.net/news/anthropic-launches-claude-opus-56-and-sonnet-56-raises-holiday-usage-limits/)、[Startup Fortune](https://startupfortune.com/anthropic-holds-claude-opus-56-at-4-and-20-to-turn-safety-and-coding-pitches-into-lock-in/) |
| Anthropic | 假期用量促銷 | 12/21 11am PT ~ 2027/01/03 4pm PT；Pro / Max / Ultra / Team / seat-based Enterprise 用量折半計入 5 小時與每週限額；不適用 API、Bedrock、Google Cloud、Microsoft Foundry | [Claude Help Center](https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion) |
| OpenAI | GPT-6.2 Cyber | 12/21 發布；GPT-6 Cyber（11/5）後繼版本，用於找 exploit、修補與紅隊驗證；僅限 Daybreak Red 申請客戶與 Amazon Bedrock | [Fortune](https://fortune.com/2026/12/21/openai-debuts-gpt-6-2-cyber-and-gpt-ada-bringing-its-model-release-count-to-over-50-for-the-year/) |
| OpenAI | GPT-Ada（Voyager 計畫） | 12/21 發布；前沿研究模型，僅開放給申請通過的少數企業與研究機構；未公布價格與規格 | [OpenAI Voyager](https://openai.com/index/voyager/)、[Fortune](https://fortune.com/2026/12/21/openai-debuts-gpt-6-2-cyber-and-gpt-ada-bringing-its-model-release-count-to-over-50-for-the-year/) |
| xAI | Grok 4.8（未證實） | Musk 於 12/17–18 表示 Grok 4.8 將於「下週」發布；截至本報告尚無官方發布紀錄 | [shattered.io](https://shattered.io/grok-4-8-next-week-grok-4-9-three-four-weeks-musk-dec-18/) |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| — | — | 無重大更新 | — |

## 自架推論生態
- 無重大更新（vLLM 最新版 v0.35.0 為 12/8 發布，不在本期範圍）

## Benchmark 與排行榜
- 無重大更新（Claude Opus 5.6 目前僅有廠商自報數據，尚未看到 LMArena / SWE-bench / Artificial Analysis 的官方榜單變動）

## 雲端平台上架
- Claude Opus 5.6 / Sonnet 5.6：據媒體報導首日即於 AWS、Google Cloud、Microsoft Foundry 提供；Opus 5.6 fast mode 先上 Google Cloud（[Neowin](https://www.neowin.net/news/anthropic-launches-claude-opus-56-and-sonnet-56-raises-holiday-usage-limits/)、[adigitalboom](https://adigitalboom.com/news/claude-opus-5-6/)）。尚未查到 Bedrock / Vertex AI 官方上架頁
- GPT-6.2 Cyber：除 OpenAI 申請制外，亦經 Amazon Bedrock 提供（[Fortune](https://fortune.com/2026/12/21/openai-debuts-gpt-6-2-cyber-and-gpt-ada-bringing-its-model-release-count-to-over-50-for-the-year/)）

## 對我的影響（自架 vLLM / 企業部署觀點）
- 經 Bedrock / Vertex / Foundry 使用 Claude 的企業可直接切換到 Opus 5.6 / Sonnet 5.6，價格不變，建議以內部 eval 比對 5.5 → 5.6 的品質與 token 用量（媒體報導 Sonnet 5.6 在 Claude Code 預設設定下用量約多 10%）
- 本期無新的 open-weight 權重或 vLLM release，自架環境不需動作
- 假期用量促銷不適用 API 與雲端平台，企業 API 成本預估不受影響

```json
{"date":"2026-12-22","range":{"from":"2026-12-21","to":"2026-12-22"},"items":[{"category":"closed","vendor":"Anthropic","title":"Claude Opus 5.6 and Sonnet 5.6 released at unchanged prices","url":"https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6","importance":"high"},{"category":"closed","vendor":"Anthropic","title":"Holiday 2026 usage promotion (Dec 21 - Jan 3, subscriptions only, not API)","url":"https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion","importance":"medium"},{"category":"closed","vendor":"OpenAI","title":"GPT-6.2 Cyber (application-only, also via Amazon Bedrock)","url":"https://fortune.com/2026/12/21/openai-debuts-gpt-6-2-cyber-and-gpt-ada-bringing-its-model-release-count-to-over-50-for-the-year/","importance":"medium"},{"category":"closed","vendor":"OpenAI","title":"GPT-Ada, first model of the Voyager frontier research program (application-only)","url":"https://openai.com/index/voyager/","importance":"medium"},{"category":"closed","vendor":"xAI","title":"Grok 4.8 expected this week per Musk (unconfirmed)","url":"https://shattered.io/grok-4-8-next-week-grok-4-9-three-four-weeks-musk-dec-18/","importance":"low"},{"category":"cloud","vendor":"Anthropic","title":"Claude Opus 5.6 / Sonnet 5.6 available on AWS, Google Cloud, Microsoft Foundry","url":"https://www.neowin.net/news/anthropic-launches-claude-opus-56-and-sonnet-56-raises-holiday-usage-limits/","importance":"high"},{"category":"cloud","vendor":"OpenAI","title":"GPT-6.2 Cyber offered through Amazon Bedrock","url":"https://fortune.com/2026/12/21/openai-debuts-gpt-6-2-cyber-and-gpt-ada-bringing-its-model-release-count-to-over-50-for-the-year/","importance":"medium"}]}
```
