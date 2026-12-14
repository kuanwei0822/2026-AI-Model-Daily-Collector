# 每日模型情報 — 2026-12-15
> 涵蓋範圍：2026-12-14 ~ 2026-12-15

## TL;DR
- OpenAI 自 12/15 起停止接受新的 self-serve fine-tuning job（既有 fine-tuned 模型可用到其 base model 退役）；Google 自 12/15 起將 Gemini 4 Argon 請求改導至 Gemini 4 Carbon（兩者皆依第三方整理，官方頁面本次無法讀取，未證實）
- Arena（LMArena）12/14 將 Safety Leaderboard Preview 擴充到 39 個模型（17 閉源、22 open-weight），新增 25 個，包含 Claude 5.5 系列、GPT-6.3 Astra、Gemini 4 系列、DeepSeek V4 Pro、Qwen4 Max、MiniMax M4 等
- 開源權重、vLLM 等推論框架、雲端平台在時間範圍內皆無重大更新（GPT-6.3 Astra 於 12/11 發布並同日上架 Bedrock，不在本次範圍內）

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| OpenAI | Self-serve fine-tuning 停止接受新 job（12/15 生效） | 自 2026-12-15 起不能再建立新的 self-serve fine-tuning job；既有 fine-tuned 模型可持續使用至其 base model 退役。依第三方整理（12/7 對照官方頁面），本次無法讀取 OpenAI 官方 deprecations 頁面，**未證實** | [Erratum 整理](https://www.erratums.com/blogs/ai-model-shutdowns-december-2026)、[OpenAI Deprecations（官方，未能讀取）](https://developers.openai.com/api/docs/deprecations) |
| Google | Gemini 4 Argon → Gemini 4 Carbon 改導（12/15 生效） | Gemini 4 Argon 已於 12/1 deprecated，12/15 起請求改由 `gemini-4-carbon` 處理；第三方提醒 Carbon 可能消耗更多 thinking tokens，成本需重估。依第三方整理，官方頁面未能讀取，**未證實** | [Erratum 整理](https://www.erratums.com/blogs/ai-model-shutdowns-december-2026)、[Gemini API Deprecations（官方，未能讀取）](https://ai.google.dev/gemini-api/docs/deprecations) |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| — | — | 無重大更新 | — |

## 自架推論生態
- 無重大更新（vLLM blog 最新文章為 12/10 的 Kimi K3.1 Pro on Vera Rubin 與 ZAYA1.5-8B-Diffusion 支援，不在範圍內；SGLang、llama.cpp、Ollama、TensorRT-LLM 未查到範圍內的 release）。來源：[vLLM blog archive](https://vllm.ai/blog/archive)

## Benchmark 與排行榜
- **Arena Safety Leaderboard Preview 擴充（2026-12-14）**：模型數擴充到 39 個（17 閉源、22 open-weight），新增 25 個，包括 Claude Fable 5.2、Claude Opus / Sonnet / Haiku 5.5、GPT-6.3 Astra、GPT-6.2 Sol / Astra、GPT-6.1 Terra、Gemini 4 Neon / Carbon / Hydrogen / Argon、Grok 4.7 / 4.6、GLM-5.4、DeepSeek V4 Pro、MiniMax M4、Qwen4 Max、Nemotron 3.5 Super VL、Beam 1.0 等。仍為 Preview。來源：[Arena Leaderboard Changelog](https://arena.ai/blog/leaderboard-changelog/)、[Arena Safety Leaderboard Preview](https://arena.ai/blog/safety-leaderboard-preview)

## 雲端平台上架
- 無重大更新（GPT-6.3 Astra 上架 Amazon Bedrock 為 12/11，不在範圍內）

## 對我的影響（自架 vLLM / 企業部署觀點）
- 若團隊依賴 OpenAI self-serve fine-tuning 做客製化，12/15 起無法再開新 job，可評估改用 open-weight 模型（如 Qwen4、DeepSeek V4 系列）在自架環境做 LoRA / full fine-tune 再以 vLLM serve
- 仍在呼叫 Gemini 4 Argon 的服務會被改導到 Carbon，建議監控 thinking token 用量與帳單，並明確改用新的 model ID
- Arena Safety Leaderboard 同時涵蓋 22 個 open-weight 模型，可作為自架模型選型時安全面向的參考（Preview 階段，方法論待觀察）

```json
{"date":"2026-12-15","range":{"from":"2026-12-14","to":"2026-12-15"},"items":[{"category":"closed","vendor":"OpenAI","title":"Self-serve fine-tuning stops accepting new jobs from 2026-12-15 (unverified against official page)","url":"https://www.erratums.com/blogs/ai-model-shutdowns-december-2026","importance":"high"},{"category":"closed","vendor":"Google","title":"Gemini 4 Argon requests rerouted to Gemini 4 Carbon from 2026-12-15 (unverified against official page)","url":"https://www.erratums.com/blogs/ai-model-shutdowns-december-2026","importance":"medium"},{"category":"benchmark","vendor":"Arena","title":"Arena Safety Leaderboard Preview expanded to 39 models (25 added)","url":"https://arena.ai/blog/leaderboard-changelog/","importance":"medium"}]}
```
