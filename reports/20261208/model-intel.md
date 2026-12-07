# 每日模型情報 — 2026-12-08
> 涵蓋範圍：2026-12-07 ~ 2026-12-08

## TL;DR
- Cohere 釋出開源語音辨識模型 Transcribe 2 與可在一般裝置上執行的 Transcribe 2 Nano（Apache 2.0，14 種語言）。
- Reflection 宣布 Beam 2 完成預訓練（839B MoE / 39B active），但權重尚未釋出、沒有 API。
- ARC Prize 2026 公布結果：四隊在 ARC-AGI-2 private set 超過 85%，ARC-AGI-3 grand prize 無人領走；其餘閉源大廠本期只有傳聞（未證實）。

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Google | Gemini 4 Krypton（未證實） | 傳聞：12/7 有使用者在 Gemini 介面錯誤訊息中看到高於 xhigh 的 thinking tier；Google 未證實 | https://www.kucoin.com/news/flash/december-ai-model-race-anthropic-google-xai-deepseek-openai-and-zhipu-to-launch-new-models |
| DeepSeek | V5 / V4.2（未證實） | 傳聞：12/7 凌晨第三方貼文暗示新模型將推出；官方無公告 | https://www.kucoin.com/news/flash/december-ai-model-race-anthropic-google-xai-deepseek-openai-and-zhipu-to-launch-new-models |
| xAI | Grok 4.8（未證實） | 傳聞：限量測試中，12/9 發布日期是社群推測 | https://www.kucoin.com/news/flash/december-ai-model-race-anthropic-google-xai-deepseek-openai-and-zhipu-to-launch-new-models |

> 本期內 Anthropic、OpenAI、Google、Mistral、Cohere 均未發現正式的新閉源模型、價格、rate limit 或 deprecation 公告。

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| Cohere Transcribe 2 / Transcribe 2 Nano | 參數量未公布 / Apache 2.0 / N/A（ASR） | 開源語音辨識模型，支援 14 種語言、自動語言偵測、word-level timestamps；Nano 定位為在一般裝置上執行；Cohere 自測 7 個英文公開測試集平均 WER 4.39%（12/7） | https://cohere.com/blog/transcribe-2 ・ https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/ |
| Reflection Beam 2（base，未釋出） | 839B MoE / 39B active，256 experts 每 token 選 8 個，pretraining context 32K / 授權未定（Beam 1 為 Apache 2.0） | 12/8 宣布完成預訓練（30.7T tokens），仍在 mid/post-training；**權重與 API 皆尚未提供、沒有發布日期**；公司宣稱以約一半算力達到 Beam 1 的 loss | https://reflection.ai/blog/pretraining-beam2 ・ https://news.sulat.com/2026/12/08/reflection-beam-2/ |
| OpenEuroLLM Prelude 9B | 9B / Apache 2.0 / 未公布 | text-only base model（非 chat），在 Leonardo 超級電腦上用 35 種語言的資料訓練；權重、訓練資料、程式碼、中間 checkpoint 全部公開（見於 12/7 報導） | https://www.techzine.eu/news/analytics/146305/openeurollm-launches-fully-open-prelude-9b-model/ |

## 自架推論生態
- llama.cpp：12/7 釋出 build b13045（pre-release）（日常 build，查得的來源未列出重點功能或新模型支援）。https://github.com/ggml-org/llama.cpp/releases/tag/b13045
- vLLM、SGLang、Ollama、TensorRT-LLM：本期無重大更新（最近一次 Ollama v0.40.21 於 12/4 加入 Qwen4-35B-A3B 支援，不在本期範圍）。
- 量化版本（AWQ / GPTQ / FP8）：無重大更新。

## Benchmark 與排行榜
- ARC Prize 2026 公布結果（12/7）：四隊在 ARC-AGI-2 private set（比賽算力限制下）超過 85%，最高 91.25%；ARC-AGI-3 比賽最高 72.56%（Tufa Labs）；US$700,000 的 ARC-AGI-3 grand prize 無人領取。https://arcprize.org/blog/arc-prize-2026-results-analysis
- Meta FAIR 推出開源 agent benchmark Mini-Frontier-Lab（12/7 報導）：29 個來自前沿 AI 實驗室實務的任務，最佳模型首次嘗試只有 3.4% 的任務達到專家門檻（僅有次級來源）。https://vibecoding.inc/articles/meta-fair-releases-mini-frontier-lab-ai-benchmark
- LMArena、SWE-bench、Artificial Analysis：本期未確認到明顯變動（LMArena changelog 本次無法讀取）。

## 雲端平台上架
- 無重大更新（AWS Bedrock、Azure AI Foundry、Google Vertex AI 在本期間內均未發現新增或下架模型的官方公告）。

## 對我的影響（自架 vLLM / 企業部署觀點）
- 若有內部轉錄 / 會議紀錄需求，Cohere Transcribe 2（Apache 2.0）可作為自架 ASR 候選，Nano 適合邊緣或 CPU 環境；正式導入前請先用自家中文 / 繁中語料驗證（Cohere 公布的 WER 是英文成績）。
- Reflection Beam 2 屬大型 MoE（839B / 39B active），即使日後釋出權重也需多卡部署；目前只需持續追蹤，不需要準備任何部署工作。

```json
{"date":"2026-12-08","range":{"from":"2026-12-07","to":"2026-12-08"},"items":[{"category":"open","vendor":"Cohere","title":"Transcribe 2 / Transcribe 2 Nano open-source ASR (Apache 2.0)","url":"https://cohere.com/blog/transcribe-2","importance":"medium"},{"category":"open","vendor":"Reflection","title":"Beam 2 finishes pretraining (839B MoE, weights not released)","url":"https://reflection.ai/blog/pretraining-beam2","importance":"medium"},{"category":"open","vendor":"OpenEuroLLM","title":"Prelude 9B fully open base model (Apache 2.0)","url":"https://www.techzine.eu/news/analytics/146305/openeurollm-launches-fully-open-prelude-9b-model/","importance":"low"},{"category":"inference","vendor":"ggml-org","title":"llama.cpp build b13045","url":"https://github.com/ggml-org/llama.cpp/releases/tag/b13045","importance":"low"},{"category":"benchmark","vendor":"ARC Prize","title":"ARC Prize 2026 results: ARC-AGI-2 top 91.25%, ARC-AGI-3 grand prize unclaimed","url":"https://arcprize.org/blog/arc-prize-2026-results-analysis","importance":"medium"},{"category":"benchmark","vendor":"Meta FAIR","title":"Mini-Frontier-Lab agent benchmark","url":"https://vibecoding.inc/articles/meta-fair-releases-mini-frontier-lab-ai-benchmark","importance":"low"},{"category":"closed","vendor":"Google","title":"Gemini 4 Krypton (unconfirmed rumor)","url":"https://www.kucoin.com/news/flash/december-ai-model-race-anthropic-google-xai-deepseek-openai-and-zhipu-to-launch-new-models","importance":"low"},{"category":"closed","vendor":"DeepSeek","title":"DeepSeek V5 / V4.2 (unconfirmed rumor)","url":"https://www.kucoin.com/news/flash/december-ai-model-race-anthropic-google-xai-deepseek-openai-and-zhipu-to-launch-new-models","importance":"low"},{"category":"closed","vendor":"xAI","title":"Grok 4.8 (unconfirmed rumor)","url":"https://www.kucoin.com/news/flash/december-ai-model-race-anthropic-google-xai-deepseek-openai-and-zhipu-to-launch-new-models","importance":"low"}]}
```
