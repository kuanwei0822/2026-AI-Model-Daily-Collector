# 每日模型情報 — 2026-12-10
> 涵蓋範圍：2026-12-09 ~ 2026-12-10

## TL;DR
- Google 於 12/09 將 Gemini Agent for Workspace 從 private preview 轉為分階段全球推出：主模型為 Gemini 4 Neon，子任務路由到 Gemini 4 Argon / Hydrogen；管理員可選擇啟用 Claude Opus 5.5、Claude Sonnet 5.5（經 Google Cloud），OpenAI 模型預計「下週」進入 preview（未列出具體型號）
- 開源權重、自架推論框架（vLLM / SGLang / llama.cpp / Ollama / TensorRT-LLM）、排行榜、雲端模型平台在本時段內，都沒有找到有明確日期的重大更新
- 12/08 的 Muse Ember 1.1、Nano Banana 3，以及 12/03 的 MiniMax M4（權重尚未釋出）都不在本次範圍內，因此不收錄

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Google | Gemini Agent for Workspace 分階段全球推出（多模型） | 12/09 發布。主模型為 Gemini 4 Neon，子任務路由到 Gemini 4 Argon、Gemini 4 Hydrogen。有選擇啟用（opt-in）的管理員，即日起可經 Google Cloud 使用 Claude Opus 5.5 / Claude Sonnet 5.5；OpenAI 模型預計「下週」在 agent 內進入 preview（未列出型號）。新的自助 Business Standard / Plus 方案不另收費；既有 Business / Enterprise 客戶在未來數週內分批開放；受監管產業的資料落地（data residency）2027 年初才逐步推出。另有個人 / 團隊 agent「minis」，以及 Agentic Data Cloud 的 Knowledge Catalog（preview） | [VentureBeat 2026-12-09](https://venturebeat.com/orchestration/google-launches-its-gemini-agent-for-workspace-with-support-for-anthropic-openai-and-new-minis-for-individual-employees) |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| — | — | 無重大更新 | — |

## 自架推論生態
- vLLM：本時段內無新的 blog 文章；最新兩篇（MixFusion in vLLM-Omni、Sleep mode）為 12/07，不在範圍內。GitHub releases 頁面這次無法取得最新版本，因此不確定本時段內是否有新 release。來源：[vLLM blog RSS](https://vllm.ai/blog/rss.xml)
- SGLang、llama.cpp、Ollama、TensorRT-LLM：無重大更新

## Benchmark 與排行榜
- 無重大更新（Arena changelog 最新一筆為 12/08：Muse Ember 1.1 (Max) 與 Gemini Nano Banana 3 加入排行榜，不在範圍內）。來源：[Arena Leaderboard Changelog](https://arena.ai/blog/leaderboard-changelog/)

## 雲端平台上架
- 無重大更新：AWS Bedrock、Azure AI Foundry、Vertex AI / Gemini Enterprise Agent Platform 在本時段內，都沒有找到有明確日期的模型上架或下架公告。Claude Opus 5.5 / Sonnet 5.5 在 Gemini Agent 內的可用性已寫在閉源區塊

## 對我的影響（自架 vLLM / 企業部署觀點）
- Google Workspace 的 agent 開始支援在多家模型之間路由（Gemini + Claude，OpenAI 即將加入），企業端「單一 agent、多模型後端」會變成常態。自架 vLLM 的服務建議維持 OpenAI-compatible API 與模型路由層，方便以後和這類 SaaS agent 並存或互相替換
- 本時段內沒有新的 open-weight 模型或 vLLM release，自架部署沒有需要立即處理的事項

```json
{"date":"2026-12-10","range":{"from":"2026-12-09","to":"2026-12-10"},"items":[{"category":"closed","vendor":"Google","title":"Gemini Agent for Workspace phased global rollout (Gemini 4 Neon; Claude Opus 5.5 / Sonnet 5.5 opt-in; OpenAI models preview next week)","url":"https://venturebeat.com/orchestration/google-launches-its-gemini-agent-for-workspace-with-support-for-anthropic-openai-and-new-minis-for-individual-employees","importance":"medium"}]}
```
