# 每日模型情報 — 2026-12-30
> 涵蓋範圍：2026-12-29 ~ 2026-12-30

## TL;DR
- 年末假期週，過去 24 小時內閉源、開源權重、雲端平台皆無有明確日期的重大發布
- vLLM 生態 12-29 有多筆 recipe 更新：新增 PaddleOCR-VL-1.8 部署 recipe、vllm-ascend 實驗性支援 Mistral Large 4（1T-A52B）、vllm-metal 支援在 Apple Silicon 上跑 LFM3-Omni
- 最近一筆值得注意的發布仍是 12-26 Ant Group Ling-3.3-flash（MIT、1M context），在本次涵蓋範圍之外，僅供參考

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| — | 無重大更新 | 涵蓋範圍內查無有明確日期的新模型、價格、context / rate limit 或 deprecation 公告 | — |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| — | — | 無重大更新（最近一筆為 12-26 Ling-3.3-flash，不在範圍內） | — |

## 自架推論生態
- **vLLM — PaddleOCR-VL-1.8 deployment recipe（2026-12-29）**：新增 PaddleOCR-VL-1.8 部署 recipe；同日另修正 PaddleOCR-VL 1.5 / 1.6 full-page parsing 問題（PR 78430）。來源：[vllm PR 78189](https://github.com/vllm-project/vllm/pull/78189)、[recipes.vllm.ai changelog](https://recipes.vllm.ai/changelog)
- **vllm-ascend — Mistral Large 4 實驗性支援（2026-12-29）**：記錄 `mistralai/Mistral-Large-4-1T-A52B` 在 Ascend 950DT 上的實驗性支援並新增 recipe；同日另有 Qwen3.6-35B-A3B W8A8 preset 還原、移除數個過期 GLM-5.3 / Qwen3.8 scenario 等維護更新。來源：[vllm-ascend PR 27584](https://github.com/vllm-project/vllm-ascend/pull/27584)
- **vllm-metal — Apple Silicon 上跑 LFM3-Omni（2026-12-29）**：新增 `LiquidAI/LFM3-Omni-2B` 與 `openbmb/MiniCPM-o-4_5` recipe。來源：[vllm-metal PR 1305](https://github.com/vllm-project/vllm-metal/pull/1305)
- SGLang、llama.cpp、Ollama、TensorRT-LLM：涵蓋範圍內查無有明確日期的重要 release

## Benchmark 與排行榜
- 無重大更新（LMArena changelog 最新一筆為 12-23，不在範圍內）

## 雲端平台上架
- 無重大更新

## 對我的影響（自架 vLLM / 企業部署觀點）
- 若有文件 / OCR 管線，可評估以 vLLM 新 recipe 部署 PaddleOCR-VL-1.8；PaddleOCR-VL 1.5 / 1.6 使用者留意 full-page parsing 修正，升級 recipe 時注意最低 vLLM 版本要求
- Mistral Large 4 在 Ascend 上仍屬實驗性，NVIDIA GPU 環境不受影響；正式部署前不建議依賴

```json
{"date":"2026-12-30","range":{"from":"2026-12-29","to":"2026-12-30"},"items":[{"category":"inference","vendor":"vLLM","title":"New deployment recipe for PaddleOCR-VL-1.8; PaddleOCR-VL 1.5/1.6 full-page parsing fix","url":"https://github.com/vllm-project/vllm/pull/78189","importance":"medium"},{"category":"inference","vendor":"vLLM (vllm-ascend)","title":"Experimental Mistral Large 4 (1T-A52B) support on Ascend 950DT","url":"https://github.com/vllm-project/vllm-ascend/pull/27584","importance":"low"},{"category":"inference","vendor":"vLLM (vllm-metal)","title":"Serve LFM3-Omni-2B and MiniCPM-o-4_5 on Apple Silicon","url":"https://github.com/vllm-project/vllm-metal/pull/1305","importance":"low"}]}
```
