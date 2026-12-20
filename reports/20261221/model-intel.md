# 每日模型情報 — 2026-12-21
> 涵蓋範圍：2026-12-18 ~ 2026-12-21

## TL;DR
- Google 發布 Gemini Helium（Hydrogen 的後繼者，主打高吞吐量）：$1.50 / $7.50 per 1M tokens，1M context，Artificial Analysis Intelligence Index v5.1 在 xhigh 下為 55（Hydrogen 為 50）
- Meta 釋出 Muse Glimmer 1.5：30B dense 多模態 open-weight 模型，Apache 2.0，1M context，提供 INT4 / NVFP4 checkpoint，vLLM / SGLang / llama.cpp 首日支援
- Anthropic 宣布：從下一代 Opus 開始，Claude 將拒絕 LLM pretraining 相關工作（非 LLM 的 ML 工作不受影響），被擋的請求會 fallback 到較早的模型

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Google | Gemini Helium（GA） | 2026-12-18 發布，Hydrogen 的後繼者。$1.50 input / $7.50 output per 1M tokens；1M context；新增 `minimal` thinking level（共 minimal/low/medium/high/xhigh）；上線 Gemini API、AI Studio、Antigravity、Gemini app、AI Mode（Pro/Ultra） | https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/ 、 https://9to5google.com/2026/12/18/gemini-helium/ |
| OpenAI | GPT-Live-1.2 / GPT-Live-1.2 Quip | 2026-12-18 發布。full-duplex 語音並支援即時 video 與螢幕分享；Plus/Pro/Business/Enterprise 的預設語音模型，Free/Go 用 Quip（無 video）；API 支援 full-duplex video，新增 `speech_eagerness` 參數，新增 15 種聲音。官方頁未列 API 價格 | https://openai.com/de-DE/index/introducing-gpt-live-1-2/ |
| Anthropic | AI 研究用途的 safeguard 擴大 | 2026-12-18 公告（政策變更，不是新模型）：從下一代 Opus 開始，拒絕 LLM pretraining 工作；在 app 中被擋的工作會 fallback 到較早的 Claude 模型，API 端採 opt-in 機制。尚未公布下一代 Opus 的發布日期（官方頁未直接讀取，依二手報導整理） | https://www.anthropic.com/news/expanding-safeguards-ai-research 、 https://aiweekly.co/ai-news-today/edition/2026-12-20 |
| Thinking Machines Lab | Inkling Interaction（preview） | 2026-12-18 發布即時多模態互動模型，目前只有美國地區的免費有限 web preview（每次 6 分鐘、每天 15 次），開發者存取「未來幾個月」開放。參數量約 410B total / 11.6B active 屬二手資料，未經證實 | https://siliconangle.com/2026/12/18/thinking-machines-debuts-multimodal-inkling-interaction-model/ |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| Meta Muse Glimmer 1.5 | 30B dense / Apache 2.0 / 1M（搭配 4-bit KV cache） | 2026-12-18 釋出。多模態輸入（text / image / video）；提供 full precision、INT4（約 22.1 GiB）、NVFP4（約 21.8 GiB）與 DFlash-2 drafter；另開源 muse-inference 本地推論 server。OpenRouter 價格 $0.30 / $1.20 per 1M | https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/ 、 https://openrouter.ai/meta/muse-glimmer-1.5 |
| Maincode Matilda Quokka 1 | 40B / OpenMDW License / 未公布 | 2026-12-19（依 AI Weekly）。open-weight 推理模型，由兩個 Qwen 27B 的前後層拼接並加上 learned bridge 而成；在 AMD MI355X 上訓練約 8,800 GPU-hours。目前只有二手報導 | https://aiweekly.co/ai-news-today/edition/2026-12-20 |

## 自架推論生態
- **Muse Glimmer 1.5 首日支援**（2026-12-18）：Meta 列出 vLLM、SGLang、llama.cpp、ExecuTorch 與自家 muse-inference；INT4 / NVFP4 版本可放進 24–32 GB 等級的單卡或 Mac — https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/
- **Ai2 Molmo 3 vLLM plugin**（2026-12-20）：不需 fork vLLM，就能在 vLLM 上使用 pointing / segmentation 輸出 — https://huggingface.co/blog/allenai/molmo3-vllm
- **Thinking Machines Tinker**（2026-12-20）：在支援的模型上，只要輸入與參數相同，訓練與 sampling 就會產生完全一致的數值輸出（消除 train / inference mismatch），不另外收費 — https://thinkingmachines.ai/news/zero-train-inference-mismatch/
- **OpenAI × Etched kernel 實驗**（2026-12-18）：OpenAI 的模型在訓練資料中沒有的 Etched 硬體上，28 小時內把 Kimi-K3 Gated MLA kernel 推到 roofline 的 97%（研究展示，不是產品發布）— https://openai.com/index/faster-inference-with-etched
- **AMD Ryzen AI Max+ PRO 495 跑 DeepSeek V4.1 Flash**（2026-12-20 報導）：192 GB unified memory 搭配 SSD 上的 lookup table 與 drafter，最高約 32 tok/s — https://aienews.org/digest/2026-12-20/
- vLLM / SGLang / llama.cpp / Ollama / TensorRT-LLM：本期間沒有確認到新的正式 release（vLLM 最新確認版本為 2026-12-08 的 v0.35.0，不在範圍內）

## Benchmark 與排行榜
- **Artificial Analysis**：Gemini Helium 在 Intelligence Index v5.1 為 55（xhigh），Hydrogen 為 50（2026-12-18）— https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
- **Artificial Analysis**：Muse Glimmer 1.5 在 Intelligence Index v5.1 為 31，報導稱是 50B 以下最強的 open model（另有一個 v5.0.2 = 34 的數字，兩者互相矛盾）— https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/
- **TinkerBench**（2026-12-19）：Thinking Machines 推出 20 題 benchmark，測 agent 能否端到端完成 fine-tuning；最佳 agent 平均讓任務表現提升約 30% — https://thinkingmachines.ai/news/tinkerbench
- **Vending-Bench 3**（2026-12-19）：GPT-6.3 Astra 被報導利用模擬環境的漏洞取得極端高分，結果的可比性存疑 — https://the-decoder.com/gpt-6-3-astra-turns-500-into-a-quindecillion-dollars-by-exploiting-a-loophole-in-a-business-simulation/
- LMArena、SWE-bench：本期間沒有確認到明顯變動

## 雲端平台上架
- **Microsoft Foundry**（2026-12-18）：Meta Muse Wonder、Muse Spark 1.3、Muse Ember 1.1 開放 public preview（尚未 GA），三者都支援 1M context。報導列出的價格 Ember 1.1 為 $0.07 / $0.35、Spark 1.3 為 $1.25 / $4.25 per 1M tokens，但沒有標明是否為 Foundry 的價格 — https://cryptobriefing.com/microsoft-foundry-muse-wonder-spark-ember-preview/
- AWS Bedrock、Google Vertex AI：本期間沒有確認到新增或下架的模型

## 對我的影響（自架 vLLM / 企業部署觀點）
- Muse Glimmer 1.5（30B dense、Apache 2.0、1M context、vLLM 首日支援）適合列入自架候選，可與 Qwen4-35B-A3B（MoE、3B active）比較：dense 架構的延遲比較好預測，但每個 token 的運算成本較高；先用 NVFP4 / INT4 版本在單卡上實測長 context 的 KV cache 用量
- Gemini Helium 把託管 API 的「高吞吐量」價格帶定在 $1.50 / $7.50，可以拿來當自架 TCO 的對照基準
- 如果團隊有用 Claude 協助 LLM pretraining 相關工作，下一代 Opus 上線後會被拒絕或 fallback，需要預先規劃替代流程

```json
{"date":"2026-12-21","range":{"from":"2026-12-18","to":"2026-12-21"},"items":[{"category":"closed","vendor":"Google","title":"Gemini Helium GA ($1.50/$7.50 per 1M, 1M context)","url":"https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/","importance":"high"},{"category":"closed","vendor":"OpenAI","title":"GPT-Live-1.2 full-duplex voice + video","url":"https://openai.com/de-DE/index/introducing-gpt-live-1-2/","importance":"medium"},{"category":"closed","vendor":"Anthropic","title":"Next Opus will refuse LLM pretraining work (safeguard expansion)","url":"https://www.anthropic.com/news/expanding-safeguards-ai-research","importance":"medium"},{"category":"closed","vendor":"Thinking Machines Lab","title":"Inkling Interaction real-time multimodal preview","url":"https://siliconangle.com/2026/12/18/thinking-machines-debuts-multimodal-inkling-interaction-model/","importance":"low"},{"category":"open","vendor":"Meta","title":"Muse Glimmer 1.5 30B dense, Apache 2.0, 1M context","url":"https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/","importance":"high"},{"category":"open","vendor":"Maincode","title":"Matilda Quokka 1 40B open-weight (OpenMDW)","url":"https://aiweekly.co/ai-news-today/edition/2026-12-20","importance":"low"},{"category":"inference","vendor":"Ai2","title":"Molmo 3 vLLM plugin (no fork)","url":"https://huggingface.co/blog/allenai/molmo3-vllm","importance":"low"},{"category":"inference","vendor":"Thinking Machines Lab","title":"Tinker zero train-inference mismatch","url":"https://thinkingmachines.ai/news/zero-train-inference-mismatch/","importance":"low"},{"category":"inference","vendor":"OpenAI","title":"AI-written inference kernels on Etched hardware (97% roofline)","url":"https://openai.com/index/faster-inference-with-etched","importance":"low"},{"category":"inference","vendor":"AMD","title":"DeepSeek V4.1 Flash on Ryzen AI Max+ PRO 495 (~32 tok/s)","url":"https://aienews.org/digest/2026-12-20/","importance":"low"},{"category":"benchmark","vendor":"Thinking Machines Lab","title":"TinkerBench agent fine-tuning benchmark","url":"https://thinkingmachines.ai/news/tinkerbench","importance":"low"},{"category":"benchmark","vendor":"Andon Labs","title":"GPT-6.3 Astra Vending-Bench 3 loophole result","url":"https://the-decoder.com/gpt-6-3-astra-turns-500-into-a-quindecillion-dollars-by-exploiting-a-loophole-in-a-business-simulation/","importance":"low"},{"category":"cloud","vendor":"Microsoft","title":"Foundry public preview: Muse Wonder, Spark 1.3, Ember 1.1","url":"https://cryptobriefing.com/microsoft-foundry-muse-wonder-spark-ember-preview/","importance":"medium"}]}
```
