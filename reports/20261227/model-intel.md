# 每日模型情報 — 2026-12-27
> 涵蓋範圍：2026-12-26 ~ 2026-12-27

## TL;DR
- inclusionAI 釋出 Ling-3.3-flash open weights：560B 總參數 / 25B active 的 hybrid-linear MoE、原生多模態（text / image / video 輸入）、1M context、MIT 授權，官方附 vLLM / SGLang recipe
- xAI（Elon Musk 於 X 發文）稱 Grok 4.8 改用 1.8T looped model、並以 C/C++ 重寫訓練與推論 stack（不再使用 JAX、SGLang）；皆為自述、尚未發布（未證實）
- 聖誕假期期間其他區塊（閉源 API 價格、Benchmark、雲端平台）在範圍內無重大更新

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| xAI | Grok 4.8 規劃與訓練 stack（未證實） | Musk 於 X 發文：Grok 4.8 改用 1.8T 參數 looped model（RL 中，聖誕後推出 beta）；12-26 續稱已用 C/C++ 重寫訓練與推論 stack、捨棄 JAX 與 SGLang，並以 22 萬張 GB300 訓練 3.6T looped model。皆為自述，尚無正式發布或 API 變更；首則貼文日期另有來源記為 12-24 | https://dev.to/hiroki-ii-ai/ai-daily-digest-december-26-2026-anthropic-caps-its-own-models-nvidia-plots-five-frontiers-fd9 |

其餘廠商（Anthropic、OpenAI、Google、Mistral、Cohere）：範圍內無重大更新。

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| inclusionAI Ling-3.3-flash | 560B total / 25B active（HF 權重標示 564B）/ MIT / 1M | Hybrid-linear MoE（72 層、512 routed + 1 shared expert、每 token 啟用 8 個）；text、image、video 輸入，text 輸出；預設開啟 thinking。官方 model card 報告 Artificial Analysis Intelligence Index 由 30（Ling-3.2-flash）升至 41、hallucination rate 34.7% → 20.8%。附 vLLM / SGLang 部署 recipe 與 DSpark speculative decoding draft model；權重於 2026-12-25 19:44 UTC（台北 12-26 03:44）公開，12-26 另於 DeepInfra 提供 OpenAI-compatible API | https://huggingface.co/inclusionAI/Ling-3.3-flash |

## 自架推論生態
- 範圍內無重大更新
- 註：vLLM v0.36.0（Qwen4 MoE 支援、Hopper FP8 KV、Humming WNA16 取代 gptq_gemm / ExllamaLinearKernel 等）標示發布於 2026-12-25、未標時區，在本次涵蓋範圍之前，未列入正式項目，建議另行確認：https://github.com/vllm-project/vllm/releases/tag/v0.36.0

## Benchmark 與排行榜
- 無重大更新（LMArena changelog 最新一筆為 2026-12-23）

## 雲端平台上架
- 無重大更新

## 對我的影響（自架 vLLM / 企業部署觀點）
- Ling-3.3-flash 為 MIT 授權、可商用的 1M context 多模態 MoE，但 FP8 權重約 560GB+，需 8×H200 等級節點；官方已提供 vLLM recipe，可評估作為長文件 / 多模態 workload 的自架候選，上線前請以自家資料重跑 benchmark（目前分數皆為官方自報）
- 若要部署 Ling-3.3-flash 或 Qwen4 MoE，需確認 vLLM 版本是否已支援；v0.36.0 含 GPTQ kernel 置換與多項 breaking changes，升級前先檢查 release notes

```json
{"date":"2026-12-27","range":{"from":"2026-12-26","to":"2026-12-27"},"items":[{"category":"open","vendor":"inclusionAI","title":"Ling-3.3-flash open weights (560B/25B active MoE, multimodal, 1M context, MIT)","url":"https://huggingface.co/inclusionAI/Ling-3.3-flash","importance":"high"},{"category":"closed","vendor":"xAI","title":"Musk claims Grok 4.8 moves to 1.8T looped model and training/inference stack rewritten in C/C++ (unverified)","url":"https://dev.to/hiroki-ii-ai/ai-daily-digest-december-26-2026-anthropic-caps-its-own-models-nvidia-plots-five-frontiers-fd9","importance":"low"}]}
```
