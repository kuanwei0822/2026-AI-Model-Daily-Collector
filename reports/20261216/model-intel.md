# 每日模型情報 — 2026-12-16
> 涵蓋範圍：2026-12-15 ~ 2026-12-16

## TL;DR
- NVIDIA 12/15 釋出 open-weight 決策模型 Nemotron 3.5 Decision：8.49B、OpenMDW 1.1、128K input，BF16 約 17 GB、NVFP4 約 7 GB（規格依二手報導）
- Google 12/15 發布 Gemini Decision 2：$0.10 / 1M input tokens、無 output token 費用、單次 request 上限 256K；同日 Lyria 4 GA，Lyria RealTime 停用
- 兩項昨日列為「未證實」的變更已由官方頁面確認，皆 12/15 生效：OpenAI 停收新的 self-serve fine-tuning job；Gemini 4 Argon 請求改導至 Gemini 4 Carbon

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Google | Gemini Decision 2（`gemini-decision-2`），2026-12-15 | 決策模型，不生成文字，對固定問題回傳機率分數。透過 Decisions API（`v1beta`）評估 text / image / video / audio / PDF。$0.10 per 1M input tokens，output 不計費，價格與前代相同；單次 request 最多 256K tokens。Google 自述在 Artificial Analysis Decision Index 以 79 分並列第一、端到端延遲 120–170 ms。可在 AI Studio 使用，企業端為 public preview | [Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)、[Gemini API changelog](https://aistudio.google.com/docs/changelog?hl=zh-tw) |
| Google | Lyria 4（`lyria-4`）GA，2026-12-15 | 音樂生成模型，僅限 paid tier，每次 request $0.10（每次編輯也計費），48 kHz stereo 輸出 | [Gemini API changelog](https://aistudio.google.com/docs/changelog?hl=zh-tw) |
| Google | Lyria RealTime 停用，2026-12-15 | `lyria-realtime-exp` 與 Live Music API（BidiGenerateMusic）已停用，沒有可直接替換的即時方案；非即時用途可改用 `lyria-4` 等模型 | [Gemini API changelog](https://aistudio.google.com/docs/changelog?hl=zh-tw) |
| Google | Gemini 4 Argon 改導至 Carbon，2026-12-15 生效 | `gemini-4-argon` 的請求改由 `gemini-4-carbon` 處理，AI Studio 也不再能選用 Argon。昨日報告列為未證實，今日已由官方 changelog 確認 | [Gemini API changelog](https://aistudio.google.com/docs/changelog?hl=zh-tw) |
| OpenAI | Self-serve fine-tuning 停收新 job，2026-12-15 生效 | 停用 `/v1/fine_tuning/jobs`、checkpoint permissions、`/alpha/graders/run`、`/alpha/graders/validate` 與 `model_limits` 等 endpoint，並移除 dashboard 的 Fine-tuning 分頁；期限由原訂 2027-01-06 提前。既有 fine-tuned 模型可繼續推論至 base model 退役。昨日報告列為未證實，今日已由官方頁面確認 | [OpenAI Deprecations](https://developers.openai.com/api/docs/deprecations#update-to-openais-self-serve-fine-tuning) |
| Anthropic | Claude API 限制與 Terraform provider breaking changes，2026-12-15 | Claude API 開始拒絕更多來自 Managed Agents `limited` network sandbox 的呼叫；Terraform provider 新版有 breaking changes，部分參數由 string 改為 object，沿用 string 會使 `terraform plan` 中止。無新模型或價格變更 | [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview) |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| NVIDIA Nemotron 3.5 Decision（2026-12-15） | 8.49B / OpenMDW 1.1（可商用）/ 128K input（131,072 tokens） | 決策模型，用於篩選、路由與分流，以 Ministral 3 系 dense Transformer 為基礎。提供 BF16（約 17 GB）與 NVFP4（約 7.09 GB；另一來源寫 4–6 GB）。Artificial Analysis Decision Index v2.1 為 66 分（NVFP4，throughput mode）。規格依二手報導，官方 model card 本次未讀取；vLLM 支援狀況未能確認 | [CellCog](https://cellcog.ai/blog/nemotron-3-5-decision/)、[Particle News](https://particle.news/story/nvidia-releases-nemotron-35-decision-open-weight-model) |

## 自架推論生態
- 無重大更新。依 PyPI，最新版本為 vLLM 0.35.0（12/08）、SGLang 1.0.0（12/01）、TensorRT-LLM 1.4.0rc7（12/14，pre-release），皆不在範圍內。
- 查核限制：本次未讀取各專案的 GitHub releases 頁面，llama.cpp 在範圍內是否有 release 未經查核。

## Benchmark 與排行榜
- **Arena（2026-12-15）**：GPT-6.3 Astra (Max) 加入 Text Arena；DeepSeek-V4.1-Flash-20261017 (Max) 加入 Agent Arena Index。changelog 未註明名次或分數。來源：[Arena Leaderboard Changelog](https://arena.ai/company/leaderboard-changelog)

## 雲端平台上架
- **Amazon Bedrock（2026-12-15）**：Claude Haiku 5.5 新增印度 geographic cross-Region inference，profile 為 `in.anthropic.claude-haiku-5-5`，涵蓋 ap-south-1 與 ap-south-2。來源：[Bedrock User Guide document history](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-ug-doc-history.html)

## 對我的影響（自架 vLLM / 企業部署觀點）
- **範圍外補充（12/14，昨日報告漏收，不計入項目數）**：DeepSeek 於 12/14 釋出 DeepSeek-V4.1-Flash-1214（MIT）。vLLM recipe 已列入 FP8 (1214) 變體，需 vLLM >= 0.31.0，權重約 476 GiB、最低 VRAM 614 GB，可放進單台 8-GPU H200 node；recipe 註明 1214 權重尚未單獨重跑驗證。使用 DeepSeek 官方 API 者，`deepseek-flash` alias 會直接切到 1214，建議先做回歸測試。來源：[vLLM Recipes](https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4.1-Flash)、[explainx](https://explainx.ai/blog/deepseek-v4-1-flash-1214-terminal-bench-4-1-61-open-weights-computer-use-parallel-tool-calls-december-2026)
- Nemotron 3.5 Decision 的大小可放進單張 24 GB GPU，適合評估作為自架的 routing / 分類 / guardrail 元件；導入前需確認推論框架支援與 OpenMDW 1.1 條款。
- 依賴 OpenAI self-serve fine-tuning 的流程已無法再開新 job，需規劃替代方案；仍呼叫 `gemini-4-argon` 的服務應明確改用新的 model ID，並監控成本與輸出差異。

```json
{"date":"2026-12-16","range":{"from":"2026-12-15","to":"2026-12-16"},"items":[{"category":"closed","vendor":"Google","title":"Gemini Decision 2 released ($0.10 per 1M input tokens, no output charge, 256K per request)","url":"https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/","importance":"medium"},{"category":"closed","vendor":"Google","title":"Lyria 4 generally available on paid tier","url":"https://aistudio.google.com/docs/changelog?hl=zh-tw","importance":"low"},{"category":"closed","vendor":"Google","title":"Lyria RealTime and Live Music API shut down","url":"https://aistudio.google.com/docs/changelog?hl=zh-tw","importance":"low"},{"category":"closed","vendor":"Google","title":"Gemini 4 Argon requests routed to Gemini 4 Carbon from 2026-12-15 (officially confirmed)","url":"https://aistudio.google.com/docs/changelog?hl=zh-tw","importance":"medium"},{"category":"closed","vendor":"OpenAI","title":"Self-serve fine-tuning stops accepting new jobs from 2026-12-15 (officially confirmed)","url":"https://developers.openai.com/api/docs/deprecations#update-to-openais-self-serve-fine-tuning","importance":"high"},{"category":"closed","vendor":"Anthropic","title":"Claude API rejects more calls from limited-network sandboxes; Terraform provider breaking changes","url":"https://platform.claude.com/docs/en/release-notes/overview","importance":"low"},{"category":"open","vendor":"NVIDIA","title":"Nemotron 3.5 Decision 8B open weights (OpenMDW 1.1)","url":"https://cellcog.ai/blog/nemotron-3-5-decision/","importance":"high"},{"category":"benchmark","vendor":"Arena","title":"GPT-6.3 Astra (Max) added to Text Arena; DeepSeek-V4.1-Flash-20261017 (Max) added to Agent Arena Index","url":"https://arena.ai/company/leaderboard-changelog","importance":"low"},{"category":"cloud","vendor":"AWS","title":"Bedrock adds India geographic cross-Region inference for Claude Haiku 5.5","url":"https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-ug-doc-history.html","importance":"low"}]}
```
