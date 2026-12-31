# 每日模型情報 — 2027-01-01
> 涵蓋範圍：2026-12-31 ~ 2027-01-01

## TL;DR
- Google Gemini 3.8 Flash / 3.7 Flash / 3.6 Flash 的 introductory 定價於 2026-12-31 結束，2027-01-01 起標準價格翻倍：input $0.75 → $1.50、output $3.75 → $7.50 / 1M tokens（cached input、Batch / Flex、Priority 同步翻倍）。依據為事前公告的排程，本次未取得 Google 官方頁面在生效後的確認
- 元旦假期前後各大廠沒有新的模型發布、API 變更或 deprecation 公告；其他區塊均無重大更新

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Google | Gemini 3.8 / 3.7 / 3.6 Flash introductory 定價到期 | 2027-01-01 起 Gemini API 標準價 input $0.75 → $1.50、output $3.75 → $7.50 / 1M tokens；cached input $0.075 → $0.15；Batch / Flex $0.375 / $1.875 → $0.75 / $3.75；Priority $1.35 / $6.75 → $2.70 / $13.50。Vertex AI 端的 50% credits back 優惠同樣到 2026-12-31 為止。Gemini 3.8 Flash TTS、3.8 Flash-Lite TTS 與 Robotics ER 2 Preview 的促銷價也同日結束 | [Gemini API pricing（官方）](https://ai.google.dev/gemini-api/docs/pricing)、[TokenCost](https://tokencost.app/blog/gemini-3-8-flash-introductory-price-expiry)、[CloudInsight](https://cloudinsight.cc/en/blog/ai-api-january-model-retirements) |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| — | — | 無重大更新 | — |

## 自架推論生態
- 無重大更新（vLLM、SGLang、llama.cpp、Ollama、TensorRT-LLM 在涵蓋範圍內都沒有找到有日期的重要 release）

## Benchmark 與排行榜
- 無重大更新

## 雲端平台上架
- 無重大更新（AWS Bedrock、Azure AI Foundry、Google Vertex AI 在涵蓋範圍內沒有找到上架或下架公告）

## 對我的影響（自架 vLLM / 企業部署觀點）
- 若有工作負載使用 Gemini 3.8 / 3.6 Flash API，單位成本從今天起約翻倍；值得重新比較自架 open-weight 模型（vLLM）與託管 API 的成本，也建議檢查帳單告警門檻
- 提醒（不是本日新消息）：OpenAI 已公告 tts-1 / tts-1-hd / gpt-4o-mini-tts 於 2027-01-06 停用，GPT-4o / GPT-4o mini / GPT-4.1 / GPT-4.1 mini 於 2027-01-14 停用，請確認相依服務已遷移（[OpenAI Deprecations](https://developers.openai.com/api/docs/deprecations)）

```json
{"date":"2027-01-01","range":{"from":"2026-12-31","to":"2027-01-01"},"items":[{"category":"closed","vendor":"Google","title":"Gemini 3.8 / 3.7 / 3.6 Flash introductory pricing ends; standard API rates double from 2027-01-01","url":"https://ai.google.dev/gemini-api/docs/pricing","importance":"high"}]}
```
