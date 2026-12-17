# 每日模型情報 — 2026-12-18
> 涵蓋範圍：2026-12-17 ~ 2026-12-18

## TL;DR
- Google 推出兩個即時語音模型 Gemini Live Duplex 1 與 Gemini Live 1（美國 12/16、台北時間 12/17），Duplex 1 為全雙工，音訊每分鐘 $0.09，含視訊 $0.105
- 補收 12/16 的 open-weight 模型：Perplexity Hydra 1 Flash（321B MoE、MIT），官方直接提供 FP8-GPTQ 權重，model card 列出可用 vLLM / SGLang 部署
- 本次查到的來源中，沒有 12/17 當日發布的新旗艦模型，也沒有 vLLM / SGLang 新版本；多數來源的快照停在 12/17，之後的消息可能未涵蓋

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Google | Gemini Live Duplex 1 與 Gemini Live 1，美國時間 2026-12-16（台北時間 12/17，依彙整站的相對時間推算） | 兩者皆可在 Google AI Studio 與 Live Interactions API 使用，有免費測試額度。**Duplex 1**（`gemini-live-duplex-1`）：可同時聽、看、說，針對英文最佳化；音訊 $0.09/分鐘、含視訊 $0.105/分鐘，靜音時間也計費，thinking tokens 另計 $1.50 / $7.50 per 1M；同時 session 上限依 tier 為 1～50。**Live 1**（`gemini-live-1`）：支援 70 種以上語言；音訊 $3 input / $12 output per 1M tokens；同時 session 上限 5～1,000。Artificial Analysis Speech to Speech Index 目前由 Duplex 1（Medium）91 分居首，Live 1（High）90 分。Google 官方公告本次未能讀取 | [The New Stack](https://thenewstack.io/gemini-live-duplex-voice/)、[DataStudios](https://www.datastudios.org/post/google-gemini-live-duplex-1-api-pricing-0-09-per-minute-gemini-live-1)、[Artificial Analysis](https://artificialanalysis.ai/speech-to-speech) |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| — | — | 無重大更新（12/16 的 Hydra 1 Flash 見文末範圍外補充） | — |

## 自架推論生態
- **Ollama v0.40.23-rc4（2026-12-16 22:06 UTC，即台北時間 12/17 06:06，pre-release）**：改善 Qwen MoE 與 Qwen4 sparse attention 在 Apple Metal / MLX 上的 kernel，加入 Nemotron Bolt、Inkling 2 Small 支援，llama.cpp 更新至 b13269；失敗的 llama-server stream 現在會回報錯誤。此為 release candidate，非正式版；依第三方整理。來源：[AI Daily by rclabs](https://daily.rclabs.in/i/ollama-v0-40-23-44308d)
- vLLM 與 SGLang：12/17 上午（UTC）產生的第三方彙整顯示過去 24 小時無新版本，之後的時段未能確認。來源：[agents-radar](https://github.com/duanyytop/agents-radar/issues/4792)
- 查核限制：各專案的 GitHub releases 與 PyPI 頁面本次未能讀取，TensorRT-LLM 沒有可用來源，狀態未確認。

## Benchmark 與排行榜
- 無重大更新（Gemini Live Duplex 1 的語音排名已併入上方；Arena 官方 changelog 本次未能讀取）

## 雲端平台上架
- 無重大更新（AWS 公告 feed 讀到的最新項目為 12/16 23:00 UTC，Google Cloud release notes 讀到 12/17，皆無範圍內的模型上架或下架；Microsoft Foundry 僅以搜尋查詢，未能確認 12 月的更新）

## 對我的影響（自架 vLLM / 企業部署觀點）
- **範圍外補充（12/16，昨日報告漏收，不計入項目數）— Perplexity Hydra 1 Flash**：321B MoE（每個 token 啟用 288 個 expert 中的 8 個），MIT，由 GLM-5.3-Flash 後訓練而成，主打多 agent 研究。官方釋出已合併的 FP8-GPTQ 權重，可用 vLLM 或 SGLang 部署，但未註明所需版本。二手資料稱權重約 328 GB、context 1,048,576 tokens，並估計實務上需 8×80 GB GPU，皆未經官方頁面證實。來源：[Hugging Face model card](https://huggingface.co/perplexity-ai/hydra-1-flash)、[DEV Community](https://dev.to/paullovelace/perplexity-hydra-1-flash-is-open-weight-under-mit-321b-research-model-legal-bench-and-self-host-2f8g)
- **範圍外補充（12/16，不計入項目數）— llama.cpp v1.2.0**：新增 llama-server service mode、Nemotron 3.5 Decision 8B 與 clef-2 支援，並改善 MoE cache。升級前留意 `/v1/responses` 因長度上限停止時改回報 `incomplete`，`/v1/embeddings` 不再接受 RANK pooling。來源：[DEV Community](https://dev.to/iiruchating/llamacpp-v120-turned-llama-server-into-a-local-inference-service-4p5p)、[AI Daily by rclabs](https://daily.rclabs.in/i/llama-cpp-v1-2-0-b45e14)
- **範圍外補充（12/16，不計入項目數）— Cohere Parse 5.1**：文件解析模型 `parse-v5.1`（2.3B、80 種語言）降至 $1.00 / 1,000 頁（原 $1.50），也上架 Microsoft Foundry 與 Amazon SageMaker。`parse-v5.0` 將於 2027-02-15 deprecated；私有部署的 5.0 container 自 12/16 後不再有 CVE 修補，仍在使用者應規劃升級。來源：[Cohere changelog](https://docs.cohere.com/changelog/parse-v5-1)、[Cohere deprecations](https://docs.cohere.com/docs/deprecations.md)

```json
{"date":"2026-12-18","range":{"from":"2026-12-17","to":"2026-12-18"},"items":[{"category":"closed","vendor":"Google","title":"Gemini Live Duplex 1 and Gemini Live 1 real-time voice models released","url":"https://thenewstack.io/gemini-live-duplex-voice/","importance":"medium"},{"category":"inference","vendor":"Ollama","title":"Ollama v0.40.23-rc4 (pre-release) with Metal/MLX MoE kernels and new model support","url":"https://daily.rclabs.in/i/ollama-v0-40-23-44308d","importance":"low"}]}
```
