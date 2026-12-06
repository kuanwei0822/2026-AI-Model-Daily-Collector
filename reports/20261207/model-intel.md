# 每日模型情報 — 2026-12-07
> 涵蓋範圍：2026-12-04 ~ 2026-12-07

## TL;DR
- Alibaba 於 12/04 開源 Qwen4-35B-A3B，是第一個 Qwen4 open-weight 模型：35B 總參數 / 3B active MoE，原生 1M context，並提供 FP8 checkpoint；vLLM 同日提供 day-0 支援（`vllm/vllm-openai:qwen4` image，FP8 + NVFP4 KV cache，單一 B300 單請求 514 tokens/s）
- Qwen4-35B-A3B 12/04 進入 LMArena Agent Arena Index 與 Code Arena: WebDev；同日 Ernie 5.5 Flash Preview 也加入 WebDev 排行
- 其餘多為小型或領域模型（Amazon Chronos-3 時間序列、Salesforce SOV-Omni-1-Mini 語音）；閉源 API 只有 Anthropic Terraform provider public beta；雲端平台上架無重大更新。12/06–12/07（週末）未查到新發布

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Anthropic | Terraform provider（public beta） | 12/04 推出，可用 Terraform 設定 Claude Managed Agents、workspaces 與成員權限；來源為官方開發者帳號貼文，未查到 docs 頁面 | [The Neuron 2026-12-04](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-4-2026/) |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| Qwen4-35B-A3B（Alibaba） | 35B 總 / 3B active MoE（另含 20B N-gram embeddings、2B MTP module）/ Apache-2.0（依報導，HF model card 本次未能讀取）/ 原生 1M | 12/04 釋出；image + text 輸入。架構為 Gated DeltaNet + Qwen Sparse Attention 混合（每 3 層 DeltaNet 配 1 層 Sparse Attention），256 routed experts（top-8）+ 1 shared。提供 BF16（72.7 GB + 41 GB N-gram table）與 FP8（39.7 GB + 20.5 GB）checkpoint | [vLLM blog](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b)、[Hugging Face](https://huggingface.co/Qwen/Qwen4-35B-A3B)、[Pandaily](https://pandaily.com/qwen4-35b-a3b-open-weights) |
| Chronos-3（Amazon） | 25M ~ 1.5B / Apache-2.0 / 32K | 12/05 報導；可用文字引導的時間序列 foundation model（非 LLM）。未找到 Amazon 官方原文 | [MarkTechPost 2026-12-05](https://www.marktechpost.com/2026/12/05/amazon-chronos-3-time-series-foundation-model/) |
| SOV-Omni-1-Mini（Salesforce） | 參數 / 授權 / context 未查證 | 12/04 報導；Salesforce Missionforce 部門以 Gemma 為基礎的 open-weight voice agent 模型 | [The Next Web](https://thenextweb.com/news/salesforce-sov-omni-1-mini-open-weight-voice-agent-model) |

註：MiniMax M4（2.74T 總 / 66B active，1M context）多家媒體於 12/04–12/05 報導，但 MiniMax 官方與各追蹤站皆列 12/03 發布，不在本次範圍內；官方表示權重「將於數週內」開源，目前尚未釋出。

## 自架推論生態
- **vLLM：Qwen4-35B-A3B day-0 支援（12/04）**：透過 `vllm/vllm-openai:qwen4`（NVIDIA Blackwell / Hopper）與 `vllm/vllm-openai-rocm:qwen4`（AMD MI350X / MI355X）image 提供，文中未給最低 vLLM 版本號。建議組合為 FP8 checkpoint + `--kv-cache-dtype nvfp4`（模型針對 NVFP4 KV cache 訓練，1M context 約 8 GiB KV cache），MTP speculative decoding（`num_speculative_tokens=3`），並有 `qwen4` tool-call / reasoning parser；N-gram table 放在 pinned host memory。AMD 路徑以 `--quantization mxfp4` 載入 BF16。官方實測單一 B300、單請求 514 tokens/s（廠商自報）。來源：[vLLM blog](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b)
- vLLM GitHub release：本次讀到的 releases 頁面為舊快取，無法確認 12/04–12/07 是否有新版本，請以 [GitHub releases](https://github.com/vllm-project/vllm/releases) 為準
- SGLang、llama.cpp、Ollama、TensorRT-LLM：無重大更新（未查到範圍內的 release）

## Benchmark 與排行榜
- LMArena（12/04）：Qwen4-35B-A3B 加入 Agent Arena Index 與 Code Arena: WebDev；Ernie 5.5 Flash Preview 加入 Code Arena: WebDev。12/05–12/07 無新紀錄。來源：[Arena Leaderboard Changelog](https://arena.ai/blog/leaderboard-changelog/)
- SWE-bench、Artificial Analysis：無重大更新

## 雲端平台上架
- 無重大更新（AWS Bedrock、Azure AI Foundry、Google Vertex AI 在範圍內皆未查到新增或下架公告）

## 對我的影響（自架 vLLM / 企業部署觀點）
- Qwen4-35B-A3B 是本期最值得評估的自架候選：3B active 推論成本低、原生 1M context，FP8 權重約 40 GB + 20 GB N-gram table（放 host memory），單張 80 GB 級 GPU 即有機會部署。注意它依賴新架構與專屬 image（`vllm/vllm-openai:qwen4`），上線前需確認是否已併入正式 vLLM release，以及既有版本鎖定流程能否接受
- NVFP4 KV cache 需要 Blackwell；Hopper 叢集須確認 KV cache dtype 的替代設定與實際長 context 記憶體用量，不要直接套用官方 B300 數字
- 授權目前依媒體報導為 Apache-2.0，企業採用前請以 Hugging Face model card 的 LICENSE 檔再確認

```json
{"date":"2026-12-07","range":{"from":"2026-12-04","to":"2026-12-07"},"items":[{"category":"open","vendor":"Alibaba","title":"Qwen4-35B-A3B 開源（35B/3B active MoE，1M context，FP8 checkpoint）","url":"https://huggingface.co/Qwen/Qwen4-35B-A3B","importance":"high"},{"category":"inference","vendor":"vLLM","title":"Qwen4-35B-A3B day-0 支援（qwen4 image、NVFP4 KV cache、MTP）","url":"https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b","importance":"high"},{"category":"benchmark","vendor":"LMArena","title":"Qwen4-35B-A3B 與 Ernie 5.5 Flash Preview 加入 Agent Arena / Code Arena WebDev","url":"https://arena.ai/blog/leaderboard-changelog/","importance":"low"},{"category":"closed","vendor":"Anthropic","title":"Terraform provider public beta（Managed Agents、workspaces、成員權限）","url":"https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-4-2026/","importance":"low"},{"category":"open","vendor":"Amazon","title":"Chronos-3 時間序列 foundation model（Apache-2.0，最大 1.5B）","url":"https://www.marktechpost.com/2026/12/05/amazon-chronos-3-time-series-foundation-model/","importance":"low"},{"category":"open","vendor":"Salesforce","title":"SOV-Omni-1-Mini open-weight voice agent 模型","url":"https://thenextweb.com/news/salesforce-sov-omni-1-mini-open-weight-voice-agent-model","importance":"low"}]}
```
