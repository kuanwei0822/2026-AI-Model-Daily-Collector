# 每日模型情報 — 2026-12-01
> 涵蓋範圍：2026-11-30 ~ 2026-12-01

## TL;DR
- Google Gemini API 今日（12/1）起兩項變更生效：`gemini-2.5-pro` / `gemini-2.5-flash` 改由 Gemini 3.8 Flash / 3.5 Flash-Lite 回應（同一 model string、依新模型計費）；Gemini 4 Argon、Carbon 結束推廣價，input/output 由 $2/$10 調為 $4/$20（每 1M tokens）。
- Gemini 4 Carbon 於 11/30 全面開放（GA），Cursor 同日併入 xAI 的 Grok Build 品牌，並開放 Anthropic、Google 與開源等第三方模型。
- 媒體報導 Anthropic 下一代 frontier model 的 pre-training 延後至少六週（原訂 11 月開始，改至 1 月），尚無官方公告可對照，屬「未證實」。

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Google | Gemini 2.5 Pro / 2.5 Flash 自動改路由 | 12/1 起 Gemini Developer API 上 `gemini-2.5-pro` 改由 `gemini-3.8-flash` 回應、`gemini-2.5-flash` 改由 `gemini-3.5-flash-lite` 回應，並依新模型計費。Gemini 3.8 Flash 為 $0.75/$3.75（2027-01-01 起調為 $1.50/$7.50），Gemini 2.5 Flash-Lite 不受影響 | https://www.datastudios.org/post/gemini-api-reroutes-gemini-2-5-pro-2-5-flash-december-1-3-8-flash-3-5-flash-lite |
| Google | Gemini 4 Argon / Carbon 調價 | 推廣價於 11/30 到期，12/1 起 input $2→$4、output $10→$20（每 1M tokens），context caching $0.10→$0.20。Gemini 4 Neon（$3/$15）因此比 Carbon 便宜 | https://criticnest.com/gemini-api-price-increase |
| Google | Gemini 4 Carbon GA | 11/30 起在 Gemini API（AI Studio、Android Studio）全面開放，原本限 Fairwind 計畫使用。官方宣稱在 CursorBench 4.0 排名第一（未經獨立驗證） | https://dev.to/hiroki-ii-ai/ai-daily-digest-november-30-2026-gemini-4-carbon-opens-wide-cursor-agents-go-multiplayer-and-1d1k |
| xAI / SpaceX | Cursor 更名為 Grok Build | 11/30 Cursor 與 Grok Build 合併成 Grok Build 品牌，Agents Window 重寫，支援 Anthropic、Google 與開源等第三方模型，並提供 Agents SDK。12/7 起 Slack、GitHub、Linear、Jira 整合中的 `@cursor` 要改用 `@build` | https://dev.to/hiroki-ii-ai/ai-daily-digest-december-1-2026-anthropic-hits-the-brakes-openai-proposes-a-superintelligence-3oj4 |
| Anthropic | 下一代 frontier model 延後（未證實） | 媒體報導 pre-training 延後至少六週，原訂 11 月開始，改至 1 月；只有二手報導，日期在 11/29 與 11/30 之間有出入 | https://www.newcastleherald.com.au/story/9400981/anthropic-delays-new-ai-model-by-at-least-six-weeks/ |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| 無重大更新 | — | 本期找不到可確認發布日期落在範圍內的新權重。China Telecom Xing4.1-Preview（285B-A17B）有出現在 11/30 的週報，但發布日期無法確認，所以不收錄 | — |

## 自架推論生態
- 無重大更新。vLLM 最新 release 仍為 v0.33.0（11/2）。SGLang、llama.cpp、Ollama、TensorRT-LLM 的 release 頁本次無法讀取，尚未確認。

## Benchmark 與排行榜
- 無重大更新

## 雲端平台上架
- 無重大更新。AWS re:Invent 2026 於 11/30 開幕（會期到 12/4），本期尚未確認 Amazon Bedrock 有新模型上架，可留意 12/1 起的 keynote。

## 對我的影響（自架 vLLM / 企業部署觀點）
- 若程式仍呼叫 `gemini-2.5-pro` / `gemini-2.5-flash`，今天起實際回應的是另一個模型（輸出品質與計費都會變），API 不會報錯。建議盡快在程式中改用明確的新 model ID，並重跑評測。
- Gemini 4 Argon/Carbon 單價翻倍。若用量大，建議重新試算成本，評估改用 Neon、Gemini 3.8 Flash，或把部分流量移回自架 vLLM。
- 使用 Cursor 整合的團隊，需要在 12/7 前把 Slack、GitHub、Jira 自動化中的 `@cursor` 改為 `@build`。

```json
{"date":"2026-12-01","range":{"from":"2026-11-30","to":"2026-12-01"},"items":[{"category":"closed","vendor":"Google","title":"gemini-2.5-pro / gemini-2.5-flash reroute to Gemini 3.8 Flash / 3.5 Flash-Lite","url":"https://www.datastudios.org/post/gemini-api-reroutes-gemini-2-5-pro-2-5-flash-december-1-3-8-flash-3-5-flash-lite","importance":"high"},{"category":"closed","vendor":"Google","title":"Gemini 4 Argon / Carbon price increase to $4/$20","url":"https://criticnest.com/gemini-api-price-increase","importance":"high"},{"category":"closed","vendor":"Google","title":"Gemini 4 Carbon generally available","url":"https://dev.to/hiroki-ii-ai/ai-daily-digest-november-30-2026-gemini-4-carbon-opens-wide-cursor-agents-go-multiplayer-and-1d1k","importance":"medium"},{"category":"closed","vendor":"xAI","title":"Cursor merged into Grok Build","url":"https://dev.to/hiroki-ii-ai/ai-daily-digest-december-1-2026-anthropic-hits-the-brakes-openai-proposes-a-superintelligence-3oj4","importance":"medium"},{"category":"closed","vendor":"Anthropic","title":"Next frontier model pre-training reportedly delayed at least six weeks (unverified)","url":"https://www.newcastleherald.com.au/story/9400981/anthropic-delays-new-ai-model-by-at-least-six-weeks/","importance":"low"}]}
```
