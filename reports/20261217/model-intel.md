# 每日模型情報 — 2026-12-17
> 涵蓋範圍：2026-12-16 ~ 2026-12-17

## TL;DR
- Google 12/16 發布資安專用模型 Gemini Titanium，僅開放給通過審核的 Fairwind Beacon 夥伴；二手報導的價格為 $6 / $30 per 1M tokens（input / output）
- Meta 12/16 移除 `muse-spark-1.3-contributor` 與 `muse-spark-1.2-contributor`，仍呼叫這兩個 ID 的 request 會失敗，需改用標準版 model ID 與價格
- Ollama 12/16 釋出 pre-release v0.40.23-rc1，加入 Nemotron 3.5 Decision 8B 支援；本次未查到範圍內的新 open-weight 模型

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Google | Gemini Titanium，2026-12-16 | 資安防禦模型，經 Fairwind Program 的 Fairwind Beacon 層級提供，限關鍵基礎設施營運者、盟國政府與獲授權的紅隊 / 資安研究單位，無一般開放計畫。Google 自述 SEC-bench Pro 92.2%、ExploitBench PLUS 63.5%、SRE-Bench 99.2%。價格 $6 input / $30 output per 1M tokens（依二手報導）。model ID 與 context window 未查到；Google 官方公告本次未能讀取 | [9to5Google](https://9to5google.com/2026/12/16/gemini-titanium/)、[explainx](https://explainx.ai/blog/gemini-titanium-fairwind-beacon-100-zero-days-48-hours-sec-bench-pro-92-2-pricing-december-2026)、[AI Weekly](https://aiweekly.co/alerts/google-debuts-gemini-titanium-cyber-model-on-fairwind-beacon) |
| Meta | Muse Spark Contributor mode 移除，2026-12-16 | `muse-spark-1.3-contributor` 與 `muse-spark-1.2-contributor` 自 Model API 與 Muse Code pay-as-you-go 移除，request 會失敗。替代為 `muse-spark-1.3` / `muse-spark-1.2`：$1.25 input、$0.15 cached input、$4.25 output per 1M tokens；官方另建議以 `muse-ember-1.1`（$0.07 / $0.002 / $0.35）作為低價選項 | [Meta Model API Pricing](https://dev.meta.ai/docs/pricing-rate-limits) |
| OpenAI | Codex CLI 0.178.0，2026-12-16 | 未設定 model 的符合資格 consumer 與 business 帳號，新對話預設改用 GPT-6.3 Astra。該模型 API 價格為 $8 input / $40 output per 1M tokens（12/11 發布時的定價，未變動） | [Releasebot（OpenAI）](https://releasebot.io/updates/openai) |
| Anthropic | Claude API tracing 擴充，2026-12-16 | tracing 開始涵蓋 advisor tool 的模型呼叫，以及 Managed Agents 的 compaction；compaction 用量移到 model-request span，原本從 compaction span 讀取用量的查詢可能需調整。未見新模型或價格變更（依第三方整理，官方頁面本次未能讀取） | [Releasebot（Claude Developer Platform）](https://releasebot.io/updates/anthropic/claude-developer-platform) |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| — | — | 無重大更新 | — |

## 自架推論生態
- **Ollama v0.40.23-rc1（2026-12-16，pre-release）**：MLX runner 加入 Nemotron 3.5 Decision 8B 支援（PR #20553）。來源：[Releasebot（Ollama）](https://releasebot.io/updates/ollama)、[PulseAugur](https://pulseaugur.com/cluster/408823-ollama-adds-nemotron-3-5-decision-8b-support-in-latest-release)
- vLLM、SGLang、TensorRT-LLM 在 PyPI 上無範圍內的新版本，最新仍為 vLLM 0.35.0（12/08）、SGLang 1.0.0（12/01）、TensorRT-LLM 1.4.0rc7（12/14，pre-release）。
- 查核限制：各專案的 GitHub releases 頁面本次未能讀取。llama.cpp 有第三方彙整提到範圍內的 rolling build，但日期與內容無法確認，未收錄。

## Benchmark 與排行榜
- 無重大更新（Arena 官方 changelog 本次未能讀取，以二手來源查詢，未發現可確認為範圍內的變動）

## 雲端平台上架
- 無重大更新（Amazon Bedrock、Microsoft Foundry、Google Vertex AI 以搜尋方式查詢；Bedrock 官方 document history 本次未能讀取）

## 對我的影響（自架 vLLM / 企業部署觀點）
- **補正昨日報告（不計入項目數）**：Nemotron 3.5 Decision 的 vLLM 支援已可由官方 model card 確認，可用 image `vllm/vllm-openai:nemotron-3.5-decision-8b`，或含 `NemotronForDecision` 支援的後續版本。授權為 OpenMDW 1.1、可商用，上限 131,072 tokens，超過會直接拒絕而非截斷；BF16 權重約 17 GB，需 NVIDIA Ampere 以上 GPU。來源：[Hugging Face model card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16)
- **範圍外補充（12/15，昨日報告漏收，不計入項目數）**：Amazon Bedrock 在英國（London，eu-west-2）新增 Claude Sonnet 5.5 與 Claude Haiku 5.5 的 in-region inference，對有英國資料落地需求的部署有用（依二手報導）。來源：[FF News](https://ffnews.com/news/amazon-bedrock-adds-claude-sonnet-5-5-and-claude-haiku-5-5-in-region-support-in--5e7a0aff)
- 團隊使用 Codex CLI 且未指定 model 者，升級到 0.178.0 後預設模型會改變，建議在設定中明確固定 model，以免用量或行為出現非預期變化。

```json
{"date":"2026-12-17","range":{"from":"2026-12-16","to":"2026-12-17"},"items":[{"category":"closed","vendor":"Google","title":"Gemini Titanium cyber defense model released to vetted Fairwind Beacon partners","url":"https://9to5google.com/2026/12/16/gemini-titanium/","importance":"high"},{"category":"closed","vendor":"Meta","title":"Muse Spark 1.3 / 1.2 Contributor model IDs removed from Model API","url":"https://dev.meta.ai/docs/pricing-rate-limits","importance":"medium"},{"category":"closed","vendor":"OpenAI","title":"Codex CLI 0.178.0 defaults new chats to GPT-6.3 Astra for eligible accounts","url":"https://releasebot.io/updates/openai","importance":"low"},{"category":"closed","vendor":"Anthropic","title":"Claude API tracing covers advisor tool calls and Managed Agents compactions","url":"https://releasebot.io/updates/anthropic/claude-developer-platform","importance":"low"},{"category":"inference","vendor":"Ollama","title":"Ollama v0.40.23-rc1 adds Nemotron 3.5 Decision 8B support (pre-release)","url":"https://releasebot.io/updates/ollama","importance":"medium"}]}
```
