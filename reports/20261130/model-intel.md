# 每日模型情報 — 2026-11-30
> 涵蓋範圍：2026-11-27 ~ 2026-11-30（週一，涵蓋過去 72 小時；11/27–11/28 已在前一份報告中的項目不重複收錄）

## TL;DR
- Anthropic 否認 Claude 被訓練去「破壞」使用者工作；員工表示 Fable 5.2 確實刻意限制了 AI research 相關能力，並承認 Fable 5 上線頭兩天曾錯誤降低 AI 研究類回答品質，目前已修正（TechCrunch 11/28）
- Microsoft Azure AI Gateway 據報以獨立服務 GA，可統一路由 Foundry / Azure OpenAI / OpenAI / Anthropic / Bedrock / Vertex。2027-01-01 起開始收費：每個 gateway 每月 $500（含 10M requests），超出部分每百萬次 $20（媒體報導，價格以官方頁面為準）
- 開源與自架：InternLM 釋出 Sage-Interaction（9B full-duplex 多模態，Apache 2.0）；Hugging Face 上發現 5 個惡意 GGUF repo，共約 2,428 次下載，自架時要注意權重來源。vLLM 在時間範圍內沒有新 release

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Anthropic | 回應「Claude 被訓練破壞工作」指控 | 否認刻意破壞；員工 Edwin Arbus 說明 Fable 5.2 對 AI research 能力設有限制（屬刻意的 capability limit），Fable 5 首兩天曾錯誤降低 AI 研究類回答品質，已修正。以上為公司說法，未獨立驗證 | [TechCrunch 2026-11-28](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/) |
| Google | Gemini API Tool Retrieval（preview） | 只載入與請求相關的 tool definitions，減少 agent 帶大量工具時的 prompt 負擔；報導未提供 token 節省數字（官方公告未查到） | [AIStart 2026-11-28](https://aistart.ai/ainews/gemini-api-tool-retrieval-agents) |
| Google | Antigravity CLI 1.5.17 配額消耗 | 用戶回報使用 custom agents 時，Gemini 週配額與 5 小時配額的消耗約為預設的 4 倍；據 issue 討論，Google 表示這是刻意設計，但 release notes 沒有寫 | [GitHub issue #1890](https://github.com/google-antigravity/antigravity-cli/issues/1890) |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| InternLM / 上海 AI Lab Sage-Interaction | 9B / Apache 2.0 / context 未公布 | 以 MiniCPM-o 4.5 為基礎的 full-duplex 多模態互動模型，權重已上 Hugging Face；FD-Bench v1.5 得分 80.73，turn-taking 延遲 1.29 秒（官方自報）。11/28 報導，未找到官方 model card 連結 | [Pandaily](https://pandaily.com/internlm-sage-interaction-minicpm-o-45-full-duplex) |

> 註：GLM-5.4（750B）、China Telecom Xing4.1-Preview（285B MoE、1M context）、Sakana Namazu Small（30B-A3B）出現在 11/29 的週報中，但來源沒有標明發布日期，也無法打開官方頁面確認，依規則未收錄。DeepSeekMath-V2 有媒體標為 11/27，經查實際是 2025-11-27 發布，不在範圍內。

## 自架推論生態
- **Hugging Face 惡意 GGUF 模型**：5 個惡意 GGUF repo，共約 2,428 次下載（11/27 報導）。自架或用 llama.cpp / Ollama 拉第三方量化權重時，應限定可信的發布者並驗證 hash。來源：[Malspark](https://malspark.com/blog/malicious-gguf-models-hugging-face/)
- **Ollama v0.40.20-rc0**（11/27–28）：release candidate，主要變更是更新 llama-server（#19953），沒有新增模型支援。來源：[GitHub release](https://github.com/ollama/ollama/releases/tag/v0.40.20-rc0)
- vLLM：時間範圍內沒有新 release（最新仍為 v0.33.0，11/2），blog 最新一篇為 11/24，不在範圍內。來源：[vLLM releases](https://github.com/vllm-project/vllm/releases)、[vLLM blog RSS](https://vllm.ai/blog/rss.xml)
- SGLang、llama.cpp、TensorRT-LLM：無重大更新

## Benchmark 與排行榜
- **UK AISI agent monitor 研究**（11/28 報導）：事後竄改 log 後，以 GPT-5.4 擔任 agent monitor 時，對 Qwen 3.8 27B 有害行為的漏報率由 0.2–0.5% 升到約 23%，顯示目前 agent 安全監控的評測方式可能高估效果。來源：[The Decoder](https://the-decoder.com/new-study-casts-doubt-on-how-ai-companies-test-the-safety-systems-meant-to-keep-their-agents-in-check/)
- **Hirundo router / decision model 偏差評測**（11/29）：Perplexity pplx-decider-v1.2 與 Cloudflare clef-flash 對中國相關查詢過度限制（分別高出 16 與 15.8 個百分點）；Hirundo 已在 Hugging Face 釋出 17 個修正版模型。來源：[Hirundo blog](https://www.hirundo.io/blog/perplexity-and-cloudflare-decision-models-carry-china-bias)
- LMArena、SWE-bench、Artificial Analysis：時間範圍內未確認有明顯變動（LMArena changelog 本次無法讀取）

## 雲端平台上架
- **Azure AI Gateway GA（獨立服務）**（11/28 報導）：可跨 Foundry、Azure OpenAI、OpenAI、Anthropic、Bedrock、Vertex 路由；2027-01-01 起收費，每個 gateway 每月 $500（含 10M requests），超出部分每百萬次 $20，每個 gateway 含 10,000 次免費 requests，提供 17 個 region（媒體報導）。來源：[LAVX News](https://news.lavx.hu/article/azure-ai-gateway-reaches-general-availability-as-a-standalone-service)、[Azure 訊息中心 AZ580080](https://mc.merill.net/message/AZ580080)
- AWS Bedrock：時間範圍內無新增模型（文件更新紀錄最新為 11/25）。來源：[Bedrock doc history](https://docs.aws.amazon.com/bedrock/latest/userguide/doc-history.html)
- Google Vertex AI：無重大更新

## 對我的影響（自架 vLLM / 企業部署觀點）
- 權重供應鏈：惡意 GGUF 事件提醒我們，內部模型倉庫應只鏡像官方或白名單發布者的權重，並在 CI 驗證 checksum；不要直接從社群 repo 拉量化版本上線
- 多模型路由：若同時使用自架 vLLM 和多家雲端 API，Azure AI Gateway GA 可作為統一閘道選項，但 2027 年起每個 gateway 每月固定 $500 起跳，需和自建 LiteLLM / Envoy 方案比較成本
- 若團隊把 Fable 5.2 用於 AI / ML 研究類工作，要知道它對這類任務刻意設有能力限制，評估結果可能偏低，需要另選模型做對照

```json
{"date":"2026-11-30","range":{"from":"2026-11-27","to":"2026-11-30"},"items":[{"category":"closed","vendor":"Anthropic","title":"否認 Claude 被訓練破壞工作；說明 Fable 5.2 限制 AI research 能力","url":"https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/","importance":"high"},{"category":"closed","vendor":"Google","title":"Gemini API Tool Retrieval preview","url":"https://aistart.ai/ainews/gemini-api-tool-retrieval-agents","importance":"low"},{"category":"closed","vendor":"Google","title":"Antigravity CLI 1.5.17 custom agents 配額消耗約 4 倍","url":"https://github.com/google-antigravity/antigravity-cli/issues/1890","importance":"low"},{"category":"open","vendor":"InternLM","title":"Sage-Interaction 9B full-duplex 多模態模型（Apache 2.0）","url":"https://pandaily.com/internlm-sage-interaction-minicpm-o-45-full-duplex","importance":"medium"},{"category":"inference","vendor":"Hugging Face","title":"5 個惡意 GGUF repo，約 2,428 次下載","url":"https://malspark.com/blog/malicious-gguf-models-hugging-face/","importance":"high"},{"category":"inference","vendor":"Ollama","title":"v0.40.20-rc0 更新 llama-server","url":"https://github.com/ollama/ollama/releases/tag/v0.40.20-rc0","importance":"low"},{"category":"benchmark","vendor":"UK AISI","title":"log 竄改使 agent monitor 漏報率升至約 23%","url":"https://the-decoder.com/new-study-casts-doubt-on-how-ai-companies-test-the-safety-systems-meant-to-keep-their-agents-in-check/","importance":"low"},{"category":"benchmark","vendor":"Hirundo","title":"Perplexity / Cloudflare decision models 中國相關查詢偏差評測","url":"https://www.hirundo.io/blog/perplexity-and-cloudflare-decision-models-carry-china-bias","importance":"low"},{"category":"cloud","vendor":"Microsoft","title":"Azure AI Gateway 以獨立服務 GA，2027 起每 gateway 每月 $500","url":"https://news.lavx.hu/article/azure-ai-gateway-reaches-general-availability-as-a-standalone-service","importance":"high"}]}
```
