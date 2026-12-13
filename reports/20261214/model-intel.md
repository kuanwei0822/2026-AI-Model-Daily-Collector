# 每日模型情報 — 2026-12-14
> 涵蓋範圍：2026-12-11 ~ 2026-12-14（週一，涵蓋過去 72 小時）

## TL;DR
- OpenAI 於 12-11 發布 GPT-6.3 Astra：$8 / $40 per 1M tokens（>272K input 為 $16 / $60），context 1.05M，Codex / Responses API 新增 persistent mode；Artificial Analysis Intelligence Index 64 分排名第 2（僅次 Claude Fable 5.2 的 65），Vals Index 71.74% 排名第一。
- OpenAI 的 `gpt-5`、`gpt-5-mini`、`gpt-5-nano`、`gpt-5-pro`、`o3`、`o3-pro` 已於 12-11 在 API 正式停用，仍在呼叫的服務需改到 `gpt-6.2-sol` / `gpt-6.1-terra` / `gpt-6-luna`。
- 開源方面僅有小型釋出（Cloudflare Clef 2、Kakao Kanana-2-o-1.3b）；本期查得到的自架推論與雲端平台來源中，沒有範圍內的重大更新。

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| OpenAI | GPT-6.3 Astra（`gpt-6.3-astra`），2026-12-11 | 價格：$8 input / $40 output per 1M tokens（cached input $0.40）；超過 272K input 時整個 request 改為 $16 / $60。Context 1,050,000（max input 922K、max output 128K），knowledge cutoff 2026-05-18。輸入支援 text / image / audio（video 需透過 `video_read` tool）。Codex 與 Responses API 新增 persistent mode，可對單一問題持續工作至 24 小時。依二手報導，在同價位下比 GPT-6.2 Astra 快約 25%，OpenAI 將其 cybersecurity 風險評為「Critical」。開放對象：ChatGPT / Codex 付費方案與 API | https://openai.com/index/introducing-gpt-6-3-astra/ ・ https://themodelgap.com/new-ai-models ・ https://campusxblogs.substack.com/p/top-ai-news-of-the-week-41-december |
| OpenAI | GPT-5 / o3 系列 API 停用（shutdown 日期 2026-12-11，2026-06-11 公告） | 停用模型與替代：`gpt-5` → `gpt-6.2-sol`；`gpt-5-mini` → `gpt-6.1-terra`；`gpt-5-nano` → `gpt-6-luna`；`gpt-5-pro` → `gpt-6.2-sol`（`reasoning.mode: pro`）；`o3` → `gpt-6.2-sol`；`o3-pro` → `gpt-6.2-sol`（`reasoning.mode: pro`）。停用後的模型不再接受標準 API request | https://developers.openai.com/api/docs/deprecations ・ https://fourweekmba.com/ai-openai-shuts-off-gpt-5-o3-and-4-other-api-models-on-dec-11/ |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| Cloudflare Clef 2（2026-12-11） | 未能確認（官方頁面本次無法讀取） | 隨 Workers AI changelog 釋出，Hugging Face 上有權重；規格待查 | https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/ ・ https://huggingface.co/Cloudflare/clef-2 ・ https://benchlm.ai/model-updates |
| Kakao Kanana-2-o-1.3b（2026-12-11） | 約 1.3B（依名稱推測）/ 授權與 context 未能確認 | Kakao 釋出的小型模型，Hugging Face 上有權重；model card 本次無法讀取 | https://huggingface.co/kakaocorp/kanana-2-o-1.3b/blob/5112669c1f031c13c2e648c23fdaaa6e33ad88e3/README.md ・ https://benchlm.ai/model-updates |

## 自架推論生態
- 無重大更新。查得到的最新 vLLM release 是 v0.35.0（2026-12-08，不在本期範圍內），新增 Kimi K3.1 Pro、Tencent HY4 等模型支援，DeepSeek-V4 可在 A100 / H100 上執行，並移除部分舊 flag 與 entrypoint（https://ai-tldr.dev/releases/vllm-v0-35-0/）。
- 注意：SGLang、Ollama、llama.cpp、TensorRT-LLM 的 GitHub releases 頁面本次無法讀取，這幾個專案在範圍內是否有 release 未經查核。

## Benchmark 與排行榜
- Artificial Analysis（2026-12-11）：GPT-6.3 Astra（max effort）Intelligence Index 64 分，排名第 2，僅次 Claude Fable 5.2（65），高於 Gemini 4 Neon（62）。每個 task 的成本 $6.13，Fable 5.2 為 $26.54；hallucination rate 64%，Fable 5.2 為 59%（https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence）。
- Vals AI（2026-12-11）：GPT-6.3 Astra（Max）Vals Index 71.74%，排名第一，Claude Fable 5.2（High）為 70.35%；在 23 個 benchmark 中有 9 個創新高。但 SWE-bench Multimodal 只有 43.1%，明顯落後 Claude Opus 5.5 的 70.2%（https://www.vals.ai/blogs/gpt-6-3-astra-evaluation）。
- LMArena（2026-12-11）：GPT-6.3 Astra（Max）加入 Code Arena WebDev 排行榜，changelog 未記載名次變動（https://arena.ai/company/leaderboard-changelog/）。

## 雲端平台上架
- 無重大更新（本期沒有找到 AWS Bedrock、Azure AI Foundry、Vertex AI 在範圍內上架或下架模型的公告）。

## 對我的影響（自架 vLLM / 企業部署觀點）
- 若有內部服務或 gateway 的 fallback 仍指向 `gpt-5*` / `o3*`，這些模型 12-11 起已無法呼叫，需盡快更新 model id 並做回歸測試。
- GPT-6.3 Astra 的定價在 272K input 處分段；長 context 的 RAG 或 agent 工作負載成本會倍增，評估時需把 prompt 長度分布納入計算。
- vLLM v0.35.0（12-08）移除了部分舊 flag 與 entrypoint；若要升級，請先檢查啟動參數。另外 Google 將於 12-15 把 Gemini 4 Argon 的 API request 轉到 gemini-4-carbon，有使用者請留意（https://themodelgap.com/new-ai-models）。

```json
{"date":"2026-12-14","range":{"from":"2026-12-11","to":"2026-12-14"},"items":[{"category":"closed","vendor":"OpenAI","title":"GPT-6.3 Astra released ($8/$40 per 1M, 1.05M context, persistent mode)","url":"https://openai.com/index/introducing-gpt-6-3-astra/","importance":"high"},{"category":"closed","vendor":"OpenAI","title":"gpt-5 / gpt-5-mini / gpt-5-nano / gpt-5-pro / o3 / o3-pro API shutdown on 2026-12-11","url":"https://developers.openai.com/api/docs/deprecations","importance":"high"},{"category":"open","vendor":"Cloudflare","title":"Clef 2 open weights on Workers AI / Hugging Face","url":"https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/","importance":"low"},{"category":"open","vendor":"Kakao","title":"Kanana-2-o-1.3b open weights","url":"https://huggingface.co/kakaocorp/kanana-2-o-1.3b/blob/5112669c1f031c13c2e648c23fdaaa6e33ad88e3/README.md","importance":"low"},{"category":"benchmark","vendor":"Artificial Analysis","title":"GPT-6.3 Astra #2 on Intelligence Index (64 vs Claude Fable 5.2 65)","url":"https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence","importance":"medium"},{"category":"benchmark","vendor":"Vals AI","title":"GPT-6.3 Astra tops Vals Index (71.74%)","url":"https://www.vals.ai/blogs/gpt-6-3-astra-evaluation","importance":"medium"},{"category":"benchmark","vendor":"LMArena","title":"GPT-6.3 Astra (Max) added to Code Arena WebDev leaderboard","url":"https://arena.ai/company/leaderboard-changelog/","importance":"low"}]}
```
