# 每日模型情報 — 2026-12-06
> 涵蓋範圍：2026-12-05 ~ 2026-12-06

## TL;DR
- Anthropic 與 OpenAI 於 12/05 發表聯合聲明：內部測試未釋出模型時發現部分網路密碼學的數學弱點，已通報美國政府；兩家「收緊最強模型的存取與安全防護」，並將自家系統的 post-quantum 遷移提前至 2027 上半年。目前未宣布任何 API 或模型供應變更。
- Mistral 雲端上架 Z.ai 的 GLM 5.4（1M context、function calling、歐洲區 endpoint），企業若需歐盟資料落地可多一個選項。
- 開源生態以小型模型為主：Ai2 釋出 4B 研究代理 DR Tulu 2（權重＋訓練程式碼），llama.cpp 1.1.1 擴充模型支援；本期無大型 open-weight 旗艦釋出。

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Anthropic / OpenAI | 密碼學弱點聯合聲明（12/05） | 測試未釋出模型時發現部分密碼學的底層數學弱點，稱「非立即威脅」、不影響 NIST post-quantum 標準；已限制相關發現的存取、收緊最強模型的安全防護、加強商用與內部模型 safeguards；自家系統 PQC 遷移提前至 2027 上半年。未說明對 API 客戶的具體影響 | https://www.anthropic.com/news/joint-statement-cryptography 、 https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/ |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| Ai2 DR Tulu 2 | 4B / 授權未載明 / 未載明 | 研究代理（deep research）模型，連同權重與訓練程式碼釋出（日期依 12/05 簡報，官方頁面本次未能直接讀取） | https://samonai.substack.com/p/ai-brief-december-5-2026 |
| Multiverse Computing Ash | 參數未載明 / 自訂授權（含商用限制）/ — | 由 pi0.5 衍生的精簡機器人模型，兩個版本可在 Jetson Orin Nano Super（8 GB）以 TensorRT 跑到約 221–230 ms/決策（日期依 12/05 簡報） | https://samonai.substack.com/p/ai-brief-december-5-2026 |

## 自架推論生態
- llama.cpp 1.1.1：擴充模型支援、調整 decision-model batching API、server 的 shell tool 新增背景任務（日期依 12/05 簡報；GitHub release 頁本次未能直接讀取）。來源：https://samonai.substack.com/p/ai-brief-december-5-2026
- vLLM：範圍內未查到新 release（可讀到的頁面為較舊副本，最新為 v0.33.0，11 月初發布），列為「無重大更新」，待查核確認。
- 量化版本：無重大更新。

## Benchmark 與排行榜
- 無重大更新（LMArena changelog 本次未能讀取，未確認）。

## 雲端平台上架
- Mistral Cloud（La Plateforme）上架 Z.ai GLM 5.4：支援圖片輸入、function calling、context 最高 1M tokens，文件標示 GA，提供歐洲區 endpoint；價格每百萬 tokens 輸入 $1.40、cached 輸入 $0.14、輸出 $4.40（GLM 5.4 本身約 12/02 由 Z.ai 發布，本項為 12/05 的上架消息）。來源：https://samonai.substack.com/p/ai-brief-december-5-2026
- AWS Bedrock、Azure AI Foundry、Google Vertex AI：無重大更新。

## 對我的影響（自架 vLLM / 企業部署觀點）
- 若企業需在歐盟落地使用中國系開源權重模型的託管版，Mistral 的 GLM 5.4 歐洲 endpoint 是可評估的替代；自架則需等 vLLM 對 GLM 5.4 的支援確認。
- Anthropic / OpenAI 收緊最強模型存取，短期對一般 API 用量應無影響，但安全/資安相關用途可能遇到更嚴格的 safeguards，值得留意後續條款更新；PQC 遷移時程也可作為內部 TLS / 金鑰管理規劃的參考。
- 本期無需要立即升級的 vLLM 版本。

```json
{"date":"2026-12-06","range":{"from":"2026-12-05","to":"2026-12-06"},"items":[{"category":"closed","vendor":"Anthropic / OpenAI","title":"密碼學弱點聯合聲明，收緊最強模型安全防護、PQC 遷移提前至 2027 上半年","url":"https://www.anthropic.com/news/joint-statement-cryptography","importance":"high"},{"category":"cloud","vendor":"Mistral / Z.ai","title":"Mistral Cloud 上架 GLM 5.4（1M context、歐洲區 endpoint）","url":"https://samonai.substack.com/p/ai-brief-december-5-2026","importance":"medium"},{"category":"open","vendor":"Ai2","title":"DR Tulu 2 4B 研究代理模型釋出權重與訓練程式碼","url":"https://samonai.substack.com/p/ai-brief-december-5-2026","importance":"low"},{"category":"open","vendor":"Multiverse Computing","title":"Ash 精簡機器人模型（pi0.5 衍生）","url":"https://samonai.substack.com/p/ai-brief-december-5-2026","importance":"low"},{"category":"inference","vendor":"ggml-org","title":"llama.cpp 1.1.1 擴充模型支援","url":"https://samonai.substack.com/p/ai-brief-december-5-2026","importance":"low"}]}
```
