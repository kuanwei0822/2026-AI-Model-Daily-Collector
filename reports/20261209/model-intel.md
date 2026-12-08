# 每日模型情報 — 2026-12-09
> 涵蓋範圍：2026-12-08 ~ 2026-12-09

## TL;DR
- Meta 於 12/08 發布閉源小模型 Muse Ember 1.1：1M context，API 價格降至 $0.07 / $0.35（每 1M input / output tokens），比 Ember 1.0 低 30%，並取消超過 200K tokens 的 3 倍加價；首週（至 12/15）免費。
- Arena (LMArena) 於 12/08 將 Muse Ember 1.1 (Max) 加入 Agent Arena Index 與 Code Arena: WebDev 排行榜。
- 開源權重、自架推論框架與雲端平台在本時段內，沒有找到有明確日期的重大更新。

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Meta | Muse Ember 1.1 | 12/08 發布的輕量多模態模型（text / image / audio / video / PDF 輸入），只透過 API 提供，不釋出權重，參數量未公開；context 1M（約 1.05M）。價格：input $0.07、output $0.35、cached input $0.002（皆為每 1M tokens），比 Ember 1.0（$0.10 / $0.50）低 30%；取消 >200K prompt 的 3x 加價；API 首週免費至 2026-12-15。提供管道：Meta Model API、Muse Code，以及合作夥伴 Google Cloud、Cloudflare、Oracle、OpenRouter、Vercel 等。Meta 自述 Artificial Analysis Intelligence Index 得分 40.8（廠商數據，未獨立驗證），定位為給大型 planner 調用的 subagent「worker model」 | https://venturebeat.com/technology/meta-launches-updated-small-proprietary-model-muse-ember-1-1-cutting-per-task-costs-in-half |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| — | — | 無重大更新 | — |

## 自架推論生態
- 無重大更新（vLLM、SGLang、llama.cpp、Ollama、TensorRT-LLM 在本時段內都沒有找到有明確日期的重要 release）

## Benchmark 與排行榜
- Arena (LMArena)：2026-12-08 將 Muse Ember 1.1 (Max) 加入 Agent Arena Index 與 Code Arena: WebDev 排行榜；changelog 沒有列出名次。來源：https://arena.ai/blog/leaderboard-changelog/

## 雲端平台上架
- 無重大更新（Muse Ember 1.1 透過 Google Cloud 等合作夥伴提供，詳見閉源區塊；AWS Bedrock、Azure AI Foundry、Vertex AI 在本時段內沒有找到有明確日期的上架或下架公告）

## 對我的影響（自架 vLLM / 企業部署觀點）
- Muse Ember 1.1 把小模型 subagent 的 API 價格拉到 $0.07 / $0.35，評估自架小型 MoE 的 TCO 時，應以此作為 API 比較基準。
- Ember 系列只提供 API、不釋出權重，無法上 vLLM 自架；有資料落地或地端需求的場景仍需選用 open-weight 模型。

```json
{"date":"2026-12-09","range":{"from":"2026-12-08","to":"2026-12-09"},"items":[{"category":"closed","vendor":"Meta","title":"Muse Ember 1.1 released: 1M context, $0.07/$0.35 per 1M tokens, free API week through 2026-12-15","url":"https://venturebeat.com/technology/meta-launches-updated-small-proprietary-model-muse-ember-1-1-cutting-per-task-costs-in-half","importance":"high"},{"category":"benchmark","vendor":"Arena","title":"Muse Ember 1.1 (Max) added to Agent Arena Index and Code Arena WebDev leaderboard","url":"https://arena.ai/blog/leaderboard-changelog/","importance":"low"}]}
```
