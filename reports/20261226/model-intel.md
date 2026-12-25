# 每日模型情報 — 2026-12-26
> 涵蓋範圍：2026-12-25 ~ 2026-12-26

## TL;DR
- 聖誕假期，閉源廠商（Anthropic / OpenAI / Google / xAI / Mistral / Cohere）在範圍內沒有新模型、價格或 deprecation 公告。
- 開源小型釋出集中在 12/25：inclusionAI Ling 3.3 Flash（MIT）、Sakana AI LongTail-TTS（非商用授權）、Muse-Glimmer-1.5-30B GGUF；三者目前只見於聚合站，官方 model card 尚未查證。
- vLLM recipes 12/25 只有 GLM-5.3 在 Ascend 上的設定維護，沒有新模型支援。

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| — | 無重大更新 | 範圍內沒有找到有明確日期的新模型、價格、context window / rate limit 或 deprecation 公告 | — |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| inclusionAI Ling 3.3 Flash | 參數未公布 / MIT / context 未公布 | 12/25 在 Hugging Face 公開釋出，不需申請。搜尋只找到 Ling 3.0 Flash 系列的 model card，3.3 版的官方頁面未查證 | https://superpowerdaily.com/signals/model-launches/2026-12 |
| Sakana AI LongTail-TTS | 參數未公布 / 非商用授權 / — | 12/25 在 Hugging Face 釋出 TTS 權重；不能用於企業商用 | https://superpowerdaily.com/signals/model-launches/2026-12 |
| Muse-Glimmer-1.5-30B（AIML API） | 30B（依名稱）/ 授權未公布 / context 未公布 | 12/25 釋出 GGUF 版本供本地推論，另有 OpenAI 相容的託管 API | https://superpowerdaily.com/signals/model-launches/2026-12 |
| PixRenderer（NUS、CUHK(SZ)、HKUST(GZ) 等） | 未公布 | 12/25 公開權重與程式碼（影像渲染模型，非 LLM） | https://superpowerdaily.com/signals/model-launches/2026-12 |

## 自架推論生態
- vLLM recipes（12/25）：vllm-ascend #28095 移除 GLM-5.3 / GLM-5.3-Flash 的 MRV2 overrides，並調整 GLM-5.3 1M context 的記憶體設定。這只是設定維護，沒有新增模型或量化格式。https://recipes.vllm.ai/changelog
- vLLM、SGLang、llama.cpp、Ollama、TensorRT-LLM：範圍內沒有確認到正式 release（SGLang、llama.cpp、Ollama 的 GitHub releases 頁面本次無法讀取，見文末備註）。

## Benchmark 與排行榜
- RSIBench（University of Waterloo 主導，12/25 發表）：新 benchmark，測試權重凍結的 agent 能否自行改進自己的 harness；Claude Opus 5 以 +8.33pp 領先。這是論文，不是排行榜變動。https://huggingface.co/papers/2612.41450
- LMArena、SWE-bench、Artificial Analysis：範圍內沒有找到明顯變動。

## 雲端平台上架
- 無重大更新（AWS Bedrock、Azure AI Foundry、Google Vertex AI 在範圍內沒有找到有日期的新增或下架公告）。

## 對我的影響（自架 vLLM / 企業部署觀點）
- 無急迫事項。Ling 3.3 Flash 採 MIT 授權，等官方 model card 和 vLLM 支援確認後，可以評估是否加入自架候選；LongTail-TTS 是非商用授權，不適合企業部署。

> 備註：12/24 有幾項消息（Google Gemini Helium for cyber、OpenAI ChatGPT/Codex 音效生成、xAI 宣布 Grok 4.8 計畫、Tencent Hy4.1 flash 開源）。這些只標到日期、沒有時間，無法確認是否落在 24 小時內，所以沒有收錄；Grok 4.8 目前只是 X 上的宣布，未證實。SGLang、llama.cpp、Ollama 的 GitHub releases 頁面本次無法讀取，這三項沒有涵蓋到。

```json
{"date":"2026-12-26","range":{"from":"2026-12-25","to":"2026-12-26"},"items":[{"category":"open","vendor":"inclusionAI","title":"Ling 3.3 Flash open weights (MIT)","url":"https://superpowerdaily.com/signals/model-launches/2026-12","importance":"medium"},{"category":"open","vendor":"Sakana AI","title":"LongTail-TTS open weights (non-commercial)","url":"https://superpowerdaily.com/signals/model-launches/2026-12","importance":"low"},{"category":"open","vendor":"AIML API","title":"Muse-Glimmer-1.5-30B GGUF","url":"https://superpowerdaily.com/signals/model-launches/2026-12","importance":"low"},{"category":"open","vendor":"NUS et al.","title":"PixRenderer weights and code","url":"https://superpowerdaily.com/signals/model-launches/2026-12","importance":"low"},{"category":"inference","vendor":"vLLM","title":"vllm-ascend GLM-5.3 recipe memory tuning (#28095)","url":"https://recipes.vllm.ai/changelog","importance":"low"},{"category":"benchmark","vendor":"University of Waterloo","title":"RSIBench self-improving agent harness benchmark","url":"https://huggingface.co/papers/2612.41450","importance":"low"}]}
```
