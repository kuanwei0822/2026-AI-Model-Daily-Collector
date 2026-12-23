# 每日模型情報 — 2026-12-24
> 涵蓋範圍：2026-12-23 ~ 2026-12-24

## TL;DR
- Z.ai 於 12/23 釋出 GLM-5.4 open weights：約 754B 總參數 / 約 32B active 的 looped MoE（中段 28 層每次 forward 跑兩次），1M context，自訂「GLM-5.4 License」（MaaS 業者 12 個月營收超過 10 億美元需先過 Z.ai 安全審查，GLM-5.3 的門檻是 100 億美元）
- vLLM 同日發布 GLM-5.4 day-0 支援（NVIDIA GB300 / AMD / Ascend）；據報導 recipe 需要 vLLM 0.37.0+ nightly，checkpoint 本身就是 MXFP8，約 780 GB
- 閉源 API 時間範圍內沒有新模型；OpenAI 發布 Codex CLI 0.180.0（`codex exec` / `codex review` 新增 `--effort` 等參數）

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| OpenAI | Codex CLI 0.180.0（12/23） | 工具 release，不是新模型：`codex exec` / `codex review` 新增 `--effort`，另有 `--verbosity`、`--reasoning-summary`、`--service-tier`、`--web-search`；符合條件的 workspace-write session 會自動做 approval review；MCP task 顯示即時進度；修正 Linux sandbox | [GitHub Release](https://github.com/openai/codex/releases/tag/rust-v0.180.0) |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| Z.ai GLM-5.4（12/23 釋出權重） | 約 754B 總參數（含 vision encoder）/ 約 32B active（256 routed experts 選 8 個，加 1 個 shared expert）；自訂 GLM-5.4 License；1M input / 128K max output | Loop Transformer 架構，中段 28 層每次 forward 跑兩次；預設 checkpoint 為 MXFP8（約 780 GB）；API 價格 $1.40 / $4.40 每 1M input / output tokens（cached input $0.26），報導指 API 無法關閉 thinking mode；廠商宣稱「可比 2T–3T 級模型」，但 model card 未附 benchmark 數字（未獨立驗證）。模型本身在 11/23 先上線 GLM Coding Plan，本次是開放權重 | [Hugging Face](https://huggingface.co/zai-org/GLM-5.4)、[flaviocopes](https://flaviocopes.com/glm-5-4/)、[AI Weekly](https://aiweekly.co/alerts/zai-opens-754b-glm-54-weights-a-loop-transformer-flagship) |

## 自架推論生態
- **vLLM：GLM-5.4 day-0 支援（12/23 官方 blog）**：支援 NVIDIA、AMD MI350、Huawei Ascend。官方數據：GB300 上單一 agentic session 約 465 tok/s/user，高併發約 65.6K tok/s/GPU。據報導 recipe 需要 vLLM 0.37.0+ nightly，預設以 4× GB300 為目標。SGLang（Blackwell / Hopper / MI350X / TPU 有測試設定；8× H200 FP8 約 256K–320K 有效 context）與 TokenSpeed 也支援；Transformers 支援仍在 PR 中。來源：[vLLM Blog](https://vllm.ai/blog/2026-12-23-glm54-day0)、[flaviocopes](https://flaviocopes.com/glm-5-4/)
- vLLM Recipes（12/23）：Ascend recipe 更新，涵蓋 Qwen3.6-35B-A3B（W4A8C8 PD 拆分）、Qwen3.5-397B-A17B、MiniMax-M3.1-Flash。來源：[vLLM Recipes changelog](https://recipes.vllm.ai/changelog)
- vLLM 正式版 release、SGLang、llama.cpp、Ollama、TensorRT-LLM：時間範圍內未查到有明確日期的重大 release

## Benchmark 與排行榜
- Arena（12/23）：Claude Opus 5.6 (High) 加入 Agent Arena Coding Index 與 Code Arena: WebDev 排行榜（changelog 未列名次）。來源：[Arena Leaderboard Changelog](https://arena.ai/blog/leaderboard-changelog/)

## 雲端平台上架
- 無重大更新

## 對我的影響（自架 vLLM / 企業部署觀點）
- GLM-5.4 是目前可自架的最大 open-weight 模型之一：MXFP8 權重約 780 GB，以 vLLM 官方 recipe 來看至少需要 4× GB300 等級，8× H200 FP8 只能跑到約 256K–320K context。若要評估，需要先準備 vLLM 0.37.0+ nightly，正式版 release 釋出前不建議上 production
- 授權門檻從 100 億美元降到 10 億美元：若以 MaaS 對外提供服務、且營收規模接近此門檻，需要法務確認；企業內部自用或嵌入自家產品不在 Clause 2 範圍內
- Looped 架構每個 token 的計算量比同樣 active 參數的 MoE 高（中段層跑兩次），容量規劃時不能直接用「32B active」估算 throughput，應以實測為準

```json
{"date":"2026-12-24","range":{"from":"2026-12-23","to":"2026-12-24"},"items":[{"category":"open","vendor":"Z.ai","title":"GLM-5.4 open weights released (754B looped MoE, ~32B active, 1M context, GLM-5.4 License)","url":"https://huggingface.co/zai-org/GLM-5.4","importance":"high"},{"category":"inference","vendor":"vLLM","title":"vLLM day-0 support for GLM-5.4 (NVIDIA GB300 / AMD / Ascend)","url":"https://vllm.ai/blog/2026-12-23-glm54-day0","importance":"medium"},{"category":"inference","vendor":"vLLM","title":"vLLM Recipes: Ascend recipe updates for Qwen3.6 / Qwen3.5 / MiniMax-M3.1-Flash","url":"https://recipes.vllm.ai/changelog","importance":"low"},{"category":"closed","vendor":"OpenAI","title":"Codex CLI 0.180.0 (--effort for exec/review, new CLI flags)","url":"https://github.com/openai/codex/releases/tag/rust-v0.180.0","importance":"low"},{"category":"benchmark","vendor":"Arena","title":"Claude Opus 5.6 (High) added to Agent Arena Coding Index and Code Arena: WebDev","url":"https://arena.ai/blog/leaderboard-changelog/","importance":"low"}]}
```
