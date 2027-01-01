# 每日模型情報 — 2027-01-02
> 涵蓋範圍：2027-01-01 ~ 2027-01-02

## TL;DR
- xAI（SpaceX Super Intelligence）於 2026-12-31（美國時間，約台北 2027-01-01）開放 Grok 5 closed beta：1.8T 參數 looped transformer、576K context，API `grok-5-beta` list price input $2 / output $6 per 1M tokens，beta 期間 5 折；僅限申請通過的使用者與部分企業 API 客戶
- Grok 5 在 Artificial Analysis Intelligence Index v5.1.1 得 60（Grok 4.7 為 34），低於 Claude Opus 5.6（65）與 GPT-6.3 Astra（61）；多數其他 benchmark 為廠商自測
- Arcee AI 於 2027-01-01 釋出 Neo-Flash-Base 與 Neo-Lite-Base 兩個 base 模型（規格未能從官方頁確認）；其餘區塊無重大更新

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| xAI（SpaceX Super Intelligence） | Grok 5 Beta | 2026-12-31（美國時間）開放 closed beta。1.8T 參數 looped transformer，context 576K tokens（Artificial Analysis 頁面列 500K；1M context 預計 beta 後推出，價格 3 倍）。API model name `grok-5-beta`，list price：<256K input $2 / cached $0.20 / output $6 per 1M tokens；≥256K 請求 input $4 / output $12；beta 期間全部 5 折。個人需申請，API 僅開放給部分企業團隊 | [pasqualepillitteri.it](https://pasqualepillitteri.it/en/news/51474/grok-5-beta-who-can-try-it-price)、[CEO Economy](https://ceoeconomy.com/article/xai-opens-closed-beta-of-1-8-trillion-parameter-grok-5-doubling-prior)、[TechEBlog](https://www.techeblog.com/grok-5-beta-release-demo-features/) |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| Arcee AI Neo-Flash-Base、Neo-Lite-Base | 未能確認（官方頁本次無法讀取） | 2027-01-01 釋出兩個 base（預訓練）模型；參數量、授權與 context 待查官方 blog / model card | [BenchLM release tracker](https://benchlm.ai/model-updates) |

## 自架推論生態
- 無重大更新（本次無法讀取 vLLM、SGLang、llama.cpp、Ollama、TensorRT-LLM 的 GitHub releases 頁面，未能確認涵蓋範圍內是否有新 release）

## Benchmark 與排行榜
- Artificial Analysis Intelligence Index v5.1.1：Grok 5（max reasoning）得 60，較 Grok 4.7（34）大幅上升；同表 Claude Opus 5.6 65、GPT-6.3 Astra 61、Gemini 4 Neon 59。AA-Briefcase Elo 1822。TeslaBench、火箭導引等數字為 SpaceXSI 內部測試，未公開驗證；未提供 SWE-bench / LMArena 分數（[pasqualepillitteri.it](https://pasqualepillitteri.it/en/news/51474/grok-5-beta-who-can-try-it-price)、[Archyde](https://www.archyde.com/spacex-launches-grok-5-beta-beats-claude-opus-5/)）

## 雲端平台上架
- 無重大更新（AWS Bedrock、Azure AI Foundry、Google Vertex AI 在涵蓋範圍內未找到上架或下架公告）

## 對我的影響（自架 vLLM / 企業部署觀點）
- Grok 5 為閉源且僅限申請的 beta，短期對自架 vLLM 部署沒有直接影響；beta 價（$1 / $3 per 1M tokens）可作為與自架 open-weight 模型比較成本的新參考點
- 提醒（不是本日新消息）：OpenAI tts-1 / tts-1-hd / gpt-4o-mini-tts 於 2027-01-06 停用，GPT-4o / GPT-4.1 系列於 2027-01-14 停用，請確認相依服務已遷移（[OpenAI Deprecations](https://developers.openai.com/api/docs/deprecations)）

```json
{"date":"2027-01-02","range":{"from":"2027-01-01","to":"2027-01-02"},"items":[{"category":"closed","vendor":"xAI","title":"Grok 5 closed beta: 1.8T params, 576K context, grok-5-beta API at $2/$6 per 1M tokens with 50% beta discount","url":"https://pasqualepillitteri.it/en/news/51474/grok-5-beta-who-can-try-it-price","importance":"high"},{"category":"open","vendor":"Arcee AI","title":"Neo-Flash-Base and Neo-Lite-Base base models released","url":"https://benchlm.ai/model-updates","importance":"low"},{"category":"benchmark","vendor":"Artificial Analysis","title":"Grok 5 scores 60 on AA Intelligence Index v5.1.1 (Opus 5.6 65, GPT-6.3 Astra 61)","url":"https://pasqualepillitteri.it/en/news/51474/grok-5-beta-who-can-try-it-price","importance":"medium"}]}
```
