# 每日模型情報 — 2026-12-05
> 涵蓋範圍：2026-12-04 ~ 2026-12-05

## TL;DR
- Alibaba 釋出第一個 Qwen4 open-weight 模型 **Qwen4-35B-A3B**（Apache 2.0、原生 1M context、多模態輸入），同步提供官方 FP8 checkpoint
- vLLM 官方 blog 發布 Qwen4-35B-A3B day-0 支援：NVFP4 KV cache、N-gram embedding 放 host memory、MTP speculative decoding；單張 B300 單請求宣稱 514 tok/s
- 閉源 API、雲端平台、排行榜在時間範圍內無重大模型更新

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| — | — | 無重大更新（Claude Platform 12/4 僅有 Enterprise 檔案檢查 hooks beta，非模型更新；OpenAI、Gemini release notes 範圍內無模型相關項目） | [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview) |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| Qwen4-35B-A3B（Alibaba） | 35B MoE、約 3B active（vLLM blog；部分媒體寫 3.8B），另含約 20B N-gram embedding 與 2B MTP head / Apache 2.0 / 原生 1,048,576 tokens | Qwen4 首個 open-weight 中型模型；架構為 Gated DeltaNet ×3 + Qwen Sparse Attention ×1 的 hybrid 區塊、256 routed experts（top-8 + 1 shared）；文字＋影像（部分來源含影片）輸入；預設開啟 thinking，可用 `reasoning_effort` 調整；官方 FP8 版 `Qwen/Qwen4-35B-A3B-FP8`。Benchmark 為廠商自報（對 Qwen3.8-Flash-Next 12 項中 6 勝 6 負），尚無獨立驗證；Qwen Cloud API 價格未公布 | [Hugging Face](https://huggingface.co/Qwen/Qwen4-35B-A3B)、[vLLM blog](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b)、[OrcaRouter](https://www.orcarouter.ai/blog/qwen4-35b-a3b-open-weights-release) |

## 自架推論生態
- **vLLM：Qwen4-35B-A3B day-0 支援（12/4）**：提供 `vllm/vllm-openai:qwen4`（NVIDIA）與 `vllm/vllm-openai-rocm:qwen4`（AMD MI350X/MI355X）映像；NVIDIA 範例 serve `Qwen/Qwen4-35B-A3B-FP8`，搭配 `--kv-cache-dtype nvfp4`、`--tool-call-parser qwen4`、`--reasoning-parser qwen4` 與 MTP speculative config（3 tokens）。N-gram table 放 pinned host memory；FP8 checkpoint 約 39.7 GB + 20.5 GB N-gram table。官方稱 1M context 僅需約 8 GiB NVFP4 KV cache；單張 B300 單請求 514 tok/s、4 並發每請求 336 tok/s（官方自測）。blog 未註明所需 vLLM 版本號。來源：[vLLM blog](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b)
- **Qwen4-35B-A3B 生態支援**：媒體報導 llama.cpp、Ollama、MLX、Unsloth GGUF（UD-Q4_K_M 約 35.2 GB）day-one 可用；SGLang 對應 PR 據報尚未 merge，目前以 cookbook 為準（未於官方 release 確認）。來源：[OrcaRouter](https://www.orcarouter.ai/blog/qwen4-35b-a3b-open-weights-release)
- vLLM GitHub、SGLang、llama.cpp、Ollama、TensorRT-LLM：時間範圍內未查到新 release

## Benchmark 與排行榜
- 無重大更新（本次未能取得 LMArena changelog 內容，未確認）

## 雲端平台上架
- 無重大更新（GPT-6 Cyber 上架 AWS Bedrock 的報導發布於 12/4，但事件本身為 12/1–12/2 re:Invent 期間，不在範圍內）

## 對我的影響（自架 vLLM / 企業部署觀點）
- Qwen4-35B-A3B 是 Apache 2.0、active 僅約 3B 的 1M context 模型，對自架 vLLM 很有吸引力；但除了 GPU 上的 FP8 權重（約 40 GB），還需約 20 GB host memory 放 N-gram table，部署前要重新估算節點 RAM
- NVFP4 KV cache 需 SM89 以上（Ada/Hopper/Blackwell），舊卡（A100 等）無法用官方建議設定，長 context 記憶體優勢會打折；建議先用官方 `qwen4` Docker 映像在自家流量上量測，不要直接採信 514 tok/s 與廠商 benchmark

```json
{"date":"2026-12-05","range":{"from":"2026-12-04","to":"2026-12-05"},"items":[{"category":"open","vendor":"Alibaba","title":"Qwen4-35B-A3B open weights（Apache 2.0、1M context、FP8 版）","url":"https://huggingface.co/Qwen/Qwen4-35B-A3B","importance":"high"},{"category":"inference","vendor":"vLLM","title":"Qwen4-35B-A3B day-0 支援（NVFP4 KV cache、MTP speculative decoding）","url":"https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b","importance":"high"}]}
```
