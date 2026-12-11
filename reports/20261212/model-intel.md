# 每日模型情報 — 2026-12-12
> 涵蓋範圍：2026-12-11 ~ 2026-12-12

## TL;DR
- OpenAI 於 12/11 發布新旗艦 GPT-6.3 Astra，API 名稱 `gpt-6.3-astra`，價格維持 $8 / $40（每 1M tokens，input / output），API standard 與 fast 模式皆加速 25%，並新增 Responses API 的 persistent mode 與音訊、影片理解。
- 依第三方價格日曆，OpenAI 舊模型 gpt-5 系列（gpt-5 / mini / nano / pro）與 o3、o3-pro 排定於 12/11 從 API 下線（原公告於 6/11）；仍在呼叫者需確認已遷移。
- Open-weight、自架推論、Benchmark、雲端平台在本時段無經確認的重大更新（Qwen4-35B-A3B 為 12/4 發布，不在範圍內）。

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| OpenAI | GPT-6.3 Astra 發布（12/11） | API model ID `gpt-6.3-astra`；價格與 GPT-6.2 Astra 相同：input $8、cached input $0.40、output $40 / 1M tokens；API standard、fast 模式速度提升 25%；Responses API / Codex 新增 persistent mode（可長時間獨立執行）；Responses API 與 Agents API 支援音訊、影片理解；ChatGPT Plus / Pro / Business / Edu / Enterprise 同步上線。官方稱 Terminal-Bench 4.1 高於 Gemini 4 Neon 與 Claude Fable 5.2（廠商自報）。Context window 未在報導中說明 | https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/ 、 https://9to5mac.com/2026/12/11/openai-gpt-6-3-astra-announcement/ |
| OpenAI | 舊模型 API 下線（排定 12/11） | gpt-5、gpt-5-mini、gpt-5-nano、gpt-5-pro、o3、o3-pro 排定 12/11 shutdown，建議替代為 GPT-5.6 Sol / Terra / Luna。來源為第三方價格日曆，尚未以 OpenAI 官方 deprecation 頁面核對 | https://www.cloudquell.com/blog/new-ai-models/ |
| Anthropic / Google | Claude Duet；Gemini Transcribe 1、Gemini Live 1（未證實） | 僅見第三方彙整（引用 X 貼文）報導 12/11 推出，無規格、價格，也未找到官方公告 | https://worldattention.com/stories/december-2026-major-technology-firms-ai-product-launches-5612fadadf |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| — | — | 無重大更新（本時段內未找到有明確日期的新權重釋出） | — |

## 自架推論生態
- 無重大更新（vLLM、SGLang、llama.cpp、Ollama 的 GitHub releases 頁面本次無法讀取最新版本，可能有遺漏）

## Benchmark 與排行榜
- 無重大更新

## 雲端平台上架
- 無重大更新（尚未看到 GPT-6.3 Astra 上架 Azure AI Foundry / AWS Bedrock 的公告）

## 對我的影響（自架 vLLM / 企業部署觀點）
- 若仍有服務呼叫 `gpt-5*` 或 `o3*` API，應立即確認是否已失效並切換到替代模型。
- GPT-6.3 Astra 價格不變、速度加快 25%，可作為閉源對照組，重新評估與自架 open-weight 模型的成本與品質差距；Azure / Bedrock 上架時程待確認。

```json
{"date":"2026-12-12","range":{"from":"2026-12-11","to":"2026-12-12"},"items":[{"category":"closed","vendor":"OpenAI","title":"GPT-6.3 Astra 發布，API gpt-6.3-astra，價格 $8/$40 不變","url":"https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/","importance":"high"},{"category":"closed","vendor":"OpenAI","title":"gpt-5 系列與 o3 / o3-pro 排定 12/11 API 下線","url":"https://www.cloudquell.com/blog/new-ai-models/","importance":"medium"},{"category":"closed","vendor":"Anthropic / Google","title":"Claude Duet、Gemini Transcribe 1 / Live 1（未證實）","url":"https://worldattention.com/stories/december-2026-major-technology-firms-ai-product-launches-5612fadadf","importance":"low"}]}
```
