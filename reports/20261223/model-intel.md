# 每日模型情報 — 2026-12-23
> 涵蓋範圍：2026-12-22 ~ 2026-12-23

## TL;DR
- Moonshot AI 於 12/22 推出 Kimi K3.2 Flash（首個 Flash 級模型，1M context、原生圖片 / 影片輸入），目前僅在 Kimi 自家 App / Kimi Code 上線；API 與 open weights 預告「未來幾週」釋出（僅媒體來源，尚無官方頁面）。
- 本期無新的閉源 API 發布、vLLM release 或雲端平台上架；12/21 的 Claude Opus 5.6 / Sonnet 5.6、GPT-6.2 Cyber、GPT-Ada 已於前一期收錄，不重複。
- 媒體 12/22 報導 Zapier AutomationBench 成本 / 完成率比較：Gemini 4 Neon 71%（約 $2.15/task）、Claude Opus 5.6 59%（約 $0.97/task）、Gemini Helium 52%（約 $0.83/task）。

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Moonshot AI | Kimi K3.2 Flash（App 端上線） | 12/22 上線 Kimi Work、Kimi Code、Kimi.com 與 App，預計 24 小時內全量開放；1M context、原生圖片與影片輸入；針對 Huawei Ascend 950DT、T-Head Zhenwu 890 等國產晶片最佳化。媒體列出價格 $0.30 / $1.20 per 1M tokens（input/output），但 API 尚未開放計費；未公布參數量與授權 | [Phemex News](https://phemex.com/news/article/moonshot-ai-launches-kimi-k32-flash-with-1mtoken-context-native-image-and-video-support-107293)、[Bitdoze 12/22 digest](https://www.bitdoze.com/news/2026-12-22/) |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| Kimi K3.2 Flash（未證實時程） | 參數 / 授權未公布 / 1M | Moonshot 表示 open weights 將於「未來幾週」釋出，目前尚無 Hugging Face 權重 | [Phemex News](https://phemex.com/news/article/moonshot-ai-launches-kimi-k32-flash-with-1mtoken-context-native-image-and-video-support-107293) |

## 自架推論生態
- 無重大更新（vLLM 最新 release 仍為 12/8 的 v0.35.0；未查到 SGLang、llama.cpp、Ollama、TensorRT-LLM 於本期範圍內有日期明確的重要 release）

## Benchmark 與排行榜
- 12/22 媒體引述 Zapier AutomationBench：Gemini 4 Neon 完成 71% 任務（約 $2.15/task）、Claude Opus 5.6（high effort）59%（約 $0.97/task）、Gemini Helium 52%（約 $0.83/task）；同文引述 WSJ，Google 於 11/29 首度在 OpenRouter 單日開發者花費超越 Anthropic（[Yahoo Finance / TIKR](https://finance.yahoo.com/technology/ai/articles/gemini-passes-openai-anthropic-daily-211014176.html)）
- LMArena、SWE-bench、Artificial Analysis 於本期範圍內未查到有明確日期的榜單變動

## 雲端平台上架
- 無重大更新（Claude Opus 5.6 / Sonnet 5.6 於 Vertex AI Model Garden、Bedrock、Foundry 的上架已於前一期收錄）

## 對我的影響（自架 vLLM / 企業部署觀點）
- Kimi K3.2 Flash 若如預告釋出 open weights，會是 1M context + 多模態的低價自架候選；建議關注 Hugging Face 釋出與 vLLM / SGLang 的支援 PR，權重未出前不需動作
- 本期無新 vLLM release，自架環境不需升級

```json
{"date":"2026-12-23","range":{"from":"2026-12-22","to":"2026-12-23"},"items":[{"category":"closed","vendor":"Moonshot AI","title":"Kimi K3.2 Flash launched in Kimi apps (1M context, image/video input); API pending","url":"https://phemex.com/news/article/moonshot-ai-launches-kimi-k32-flash-with-1mtoken-context-native-image-and-video-support-107293","importance":"medium"},{"category":"open","vendor":"Moonshot AI","title":"Kimi K3.2 Flash open weights announced for coming weeks (unconfirmed timing)","url":"https://phemex.com/news/article/moonshot-ai-launches-kimi-k32-flash-with-1mtoken-context-native-image-and-video-support-107293","importance":"low"},{"category":"benchmark","vendor":"Zapier","title":"AutomationBench cost/completion comparison: Gemini 4 Neon, Claude Opus 5.6, Gemini Helium","url":"https://finance.yahoo.com/technology/ai/articles/gemini-passes-openai-anthropic-daily-211014176.html","importance":"low"}]}
```
