# 每日模型情報 — 2026-12-29
> 涵蓋範圍：2026-12-28 ~ 2026-12-29

## TL;DR
- 年末假期週，過去 24 小時沒有主要廠商發布新模型、新權重或推論框架 release。
- Inception Mercury API 依其 wind-down 公告於 2026-12-28 為最後服務日；同日四個 Gemini preview 模型從 OpenRouter 下架（二手來源彙整，官方頁面本次未能直接讀取）。
- OpenRouter 免費模型週排行（12-28）：Gemma 4 26B A4B (free) 取代 Gemma 4 31B 成為第一。

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Inception | Mercury API 停止服務 | 依 wind-down 公告，API 服務至 2026-12-28 為止，之後停止；使用者需完成遷移。本次未能直接讀取官方頁面，日期取自二手彙整 | https://docs.inceptionlabs.ai/support/wind-down ；https://csuite.so/blog/ai-models-roundup-december-2026 |
| Google / OpenRouter | 四個 Gemini preview 模型自 OpenRouter 下架 | 依 12-17 公告於 2026-12-28 下架（非 Google 官方 API deprecation；細節以二手彙整為準） | https://csuite.so/blog/ai-models-roundup-december-2026 |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| — | — | 無重大更新 | — |

## 自架推論生態
- 無重大更新（最近一次為 vLLM v0.36.0，2026-12-25 發布，不在本次範圍內）

## Benchmark 與排行榜
- OpenRouter 免費模型週排行（2026-12-28，第三方 ZeroOptimize 分數）：Google Gemma 4 26B A4B (free) 升為第一，取代 Gemma 4 31B (free)；新增 Particle AI Particle-1 (free, 1M context)；ScaleDown Toolcall Fast 退出免費名單。屬社群排行，參考價值有限。來源：https://github.com/bhardwajRahul/free-ai-models/releases/tag/week-2026-12-28

## 雲端平台上架
- 無重大更新

## 對我的影響（自架 vLLM / 企業部署觀點）
- 若有任何流程仍呼叫 Inception Mercury API，12-28 後已停止服務，需確認已切換至替代模型。
- 假期期間官方發布稀少，可利用空檔評估 12-25 的 vLLM v0.36.0（前一份報告範圍）升級：注意其 breaking changes（`LLM(chat_template=...)` deprecated、out-of-range `top_k` 回傳 HTTP 400）。

```json
{"date":"2026-12-29","range":{"from":"2026-12-28","to":"2026-12-29"},"items":[{"category":"closed","vendor":"Inception","title":"Mercury API wind-down: last day 2026-12-28","url":"https://docs.inceptionlabs.ai/support/wind-down","importance":"medium"},{"category":"closed","vendor":"Google / OpenRouter","title":"Four Gemini preview models removed from OpenRouter on 2026-12-28","url":"https://csuite.so/blog/ai-models-roundup-december-2026","importance":"low"},{"category":"benchmark","vendor":"OpenRouter (community ranking)","title":"Free AI models weekly ranking: Gemma 4 26B A4B (free) new #1","url":"https://github.com/bhardwajRahul/free-ai-models/releases/tag/week-2026-12-28","importance":"low"}]}
```
