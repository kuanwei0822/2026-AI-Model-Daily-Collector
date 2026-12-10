# 每日模型情報 — 2026-12-11
> 涵蓋範圍：2026-12-10 ~ 2026-12-11

## TL;DR
- Google 推出 Gemini Transcribe 1（batch，93 語言、單次最長 8 小時音訊）與 Gemini Transcribe Live 1（streaming，88 語言），接替 Gemini 3.5 Transcribe 系列，Gemini API / AI Studio 已可用
- Anthropic Claude Duet 據報導結束 research preview、取消 waitlist（Pro / Max / Ultra / Team，150+ 國家）；目前只有聚合站與二手報導，官方公告未查證（未證實）
- 開源端以小型專用模型為主：Zyphra ZAYA1.5-8B-Diffusion（diffusion 解碼）、Grafana O11y-1 Flash（Qwen3.8-27B 微調）與 Gavel-1；細節皆未能讀取官方頁面確認

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Google | Gemini Transcribe 1 / Gemini Transcribe Live 1 | 新 Gemini Audio 命名下的首批模型，接替 Gemini 3.5 Transcribe / Transcribe Live。Transcribe 1（`gemini-transcribe-1`）：93 語言、單次最長 8 小時、word-level timestamps、最多 8 位講者（15 分鐘以內錄音）、比 3.5 Transcribe 快約 30%。Live 1（`gemini-transcribe-live-1`）：88 語言、支援 8kHz 電話音訊。兩者皆支援最多 1,000 個自訂詞彙。Google 自報 WER：Transcribe 1 2.2%、Live 1 2.6%（streaming）。Gemini Developer API / AI Studio 已上線；定價各報導說法不一，以官方 pricing 頁為準 | [testingcatalog](https://www.testingcatalog.com/google-launches-gemini-transcribe-1-and-transcribe-live-1/)、[Unite.AI](https://www.unite.ai/google-launches-gemini-transcribe-models-for-live-and-batch-audio/)、[Google blog（官方，未直接讀取）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) |
| Anthropic | Claude Duet 結束 research preview（未證實） | 據報導 12/10 移除 research preview 標籤與 waitlist，開放 Pro / Max / Ultra / Team 訂閱者、150+ 國家；聚合站摘要稱執行於 Claude Opus 5.5、不含 EEA / UK / 瑞士。官方 release notes 本次無法讀取，僅有二手來源 | [rclabs 12/10 彙整](https://daily.rclabs.in/day/2026-12-10)、[Archyde](https://www.archyde.com/google-anthropic-openai-meta-roll-out-major-ai-agent-and-health-updates/) |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| Zyphra ZAYA1.5-8B-Diffusion | 8B / 授權未查證 / Context 未查證 | self-speculative diffusion 解碼，宣稱解碼最快為 autoregressive 的 2.1 倍；聚合站摘要另稱 SWE-bench Verified 61.1%、單張 B200 約 1,200 tokens/s（廠商自報，官方頁面未能讀取） | [rclabs 12/10 彙整](https://daily.rclabs.in/day/2026-12-10) |
| Grafana Labs O11y-1 Flash / Gavel-1 | O11y-1 Flash 為 Qwen3.8-27B 微調 / 授權未查證 / Context 未查證 | O11y-1 Flash 針對 observability 任務（11,976 筆訓練樣本）；Gavel-1 用於判斷 agent 是否遵從使用者要求。官方新聞稿頁面未能讀取，細節來自聚合站摘要 | [Grafana 新聞稿（未直接讀取）](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models)、[rclabs 12/10 彙整](https://daily.rclabs.in/day/2026-12-10) |
| Nanbeige4.3-3B | 3B / 授權未查證 / Context 未標示 | Opper release tracker 12/10 收錄的小型模型，無其他規格資訊（low） | [Opper Model Releases](https://opper.ai/model-releases) |

## 自架推論生態
- vLLM、SGLang、llama.cpp、Ollama、TensorRT-LLM：本次無法確認是否有新 release（GitHub releases 頁面與 API 在本次執行中皆無法存取，取得的 vLLM 頁面為 11/05 舊快取）；以下非完整結果
- 無其他可確認日期的重大更新

## Benchmark 與排行榜
- Artificial Analysis streaming 語音轉文字：Google 稱 Gemini Transcribe Live 1 以 2.6% WER 排名第 3（Google 自報）。來源：[testingcatalog](https://www.testingcatalog.com/google-launches-gemini-transcribe-1-and-transcribe-live-1/)
- Hugging Face 發布 recall-eval：評估 agent memory 能否取回過去對話與 coding session 資訊，含三種語言 transcript。來源：[The Neuron 2026-12-10](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-10-2026/)

## 雲端平台上架
- 無重大更新（AWS Bedrock、Azure AI Foundry、Vertex AI 在時間範圍內未找到可確認的上架或下架公告；Gemini Transcribe 1 報導稱已在 Gemini for business API 提供）

## 對我的影響（自架 vLLM / 企業部署觀點）
- 語音轉文字若走雲端，Gemini Transcribe 1 的 8 小時單檔與自訂詞彙可評估作為會議 / 客服錄音轉寫選項；自架則仍以 open-weight ASR 為主，可留意先前（12/07）Cohere Transcribe 2 的開源版本
- Grafana O11y-1 Flash 基於 Qwen3.8-27B，若授權允許，27B dense 規模在單機 vLLM 上可部署，適合 observability 場景試用；需先確認授權
- 推論引擎本次無法查證 release，建議人工檢查 vLLM / SGLang GitHub releases 後再決定是否升級

```json
{"date":"2026-12-11","range":{"from":"2026-12-10","to":"2026-12-11"},"items":[{"category":"closed","vendor":"Google","title":"Gemini Transcribe 1 與 Gemini Transcribe Live 1 發布","url":"https://www.testingcatalog.com/google-launches-gemini-transcribe-1-and-transcribe-live-1/","importance":"high"},{"category":"closed","vendor":"Anthropic","title":"Claude Duet 結束 research preview、取消 waitlist（未證實）","url":"https://daily.rclabs.in/day/2026-12-10","importance":"medium"},{"category":"open","vendor":"Zyphra","title":"ZAYA1.5-8B-Diffusion","url":"https://daily.rclabs.in/day/2026-12-10","importance":"medium"},{"category":"open","vendor":"Grafana Labs","title":"O11y-1 Flash 與 Gavel-1 open-weight 模型","url":"https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models","importance":"medium"},{"category":"open","vendor":"Nanbeige","title":"Nanbeige4.3-3B","url":"https://opper.ai/model-releases","importance":"low"},{"category":"benchmark","vendor":"Google","title":"Gemini Transcribe Live 1 在 Artificial Analysis streaming WER 排名第 3（自報）","url":"https://www.testingcatalog.com/google-launches-gemini-transcribe-1-and-transcribe-live-1/","importance":"low"},{"category":"benchmark","vendor":"Hugging Face","title":"recall-eval agent memory benchmark","url":"https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-10-2026/","importance":"low"}]}
```
