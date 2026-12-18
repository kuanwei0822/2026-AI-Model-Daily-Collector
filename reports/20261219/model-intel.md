# 每日模型情報 — 2026-12-19
> 涵蓋範圍：2026-12-18 ~ 2026-12-19

## TL;DR
- Mistral 釋出 open-weight 預覽版 Mistral 5 Flash（422B）與 Nano（95B，單張 H100 可跑），但集團營收超過 10 億美元或對外提供模型服務者須另簽商業授權，且目前官方部署方式是 Mistral 維護的 vLLM fork
- Google 12/18 推出 Gemini Helium（`gemini-helium`，GA），價格與 Hydrogen 同為 $1.50 / $7.50 per 1M tokens，Artificial Analysis Intelligence Index v5.1 為 55 分（Hydrogen 50 分）
- Meta 12/18 釋出 Muse Glimmer 1.5（約 30B，Apache 2.0），附 INT4 / NVFP4 權重；同日 Muse Wonder、Spark 1.3、Ember 1.1 在 Microsoft Foundry 開放 public preview

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Google | Gemini Helium（部分媒體稱 Gemini 4 Helium），2026-12-18 | model ID `gemini-helium`，Google Cloud 文件標示 GA，可用區域為 `global`、`us`，**不支援 `eu`**。$1.50 input / $7.50 output per 1M tokens，與 Gemini 4 Hydrogen 相同。Context 1,048,576 tokens（input、thinking、output 共用），單次 output 預設上限 65,536。二手資料另稱 cached input $0.075、不支援 explicit context caching，且 `top_k` 在 Interactions API 會回 400。查到的資料沒有 rate limit 與 Hydrogen 停用日期 | [Google Cloud 文件](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium)、[Quartz](https://qz.com/google-gemini-helium-coding-costs-ai-model-121826)、[CellCog](https://cellcog.ai/blog/gemini-helium/)、[explainx](https://explainx.ai/blog/gemini-helium-launch-pricing-1-50-7-50-benchmarks-vs-hydrogen-december-2026) |
| Meta | Muse Realtime Voice，2026-12-17（來源標示日期） | 即時語音 API，每分鐘 $0.02，委派推理的 tokens 另計；200 種以上聲音、11 種語言。Meta 官方頁面本次未能讀取 | [AI Token Cost](https://aitokencost.dev/ai-api-price-changes/)、[The Neuron](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-18-2026/) |
| Anthropic | Claude API TLS 憑證改用 P-384，2026-12-18 | Claude API、Console、claude.ai 的憑證改為 P-384 金鑰。使用 TLS 1.2 且不支援 P-384 的 client 或 proxy，需啟用 TLS 1.3（建議）或 P-384；有做 certificate pinning 者需檢查 pin。官方未列切換日期，並預告未來將要求 TLS 1.3 | [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview) |
| xAI | Grok 4.8 預告（**未證實**），2026-12-17（來源標示日期） | 依二手報導，Musk 稱 Grok 4.8 為 1.7T 參數、將於「下週」推出，並表示仍非領先模型。尚無價格、API 或 benchmark | [DEV Community](https://dev.to/paullovelace/grok-48-ships-next-week-17-trillion-parameters-grok-49-in-january-and-a-36t-training-run-on-16co) |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| Mistral 5 Flash / Nano（preview），2026-12-17（台北時間約 12/18 凌晨前後） | Flash：422.1B total / 24.1B active；Nano：95.2B total / 6.7B active。Mistral 5 Ecosystem Open-Weight License（修改版 MIT，有商用限制）。Context 1M | 支援 text + image input。授權限制：集團營收於任意連續 12 個月超過 10 億美元，或經營 Model-as-a-Service，須另簽商業授權；內部測試與 benchmark 除外（條文依二手引述，未直接讀到 LICENSE）。權重：Nano 為 MXFP8 trunk + MXFP4 experts（約 58 GiB），Flash 為 BF16 trunk + MXFP4 experts（約 241 GiB）。API 價格：Flash $0.21 / $0.60、Nano $0.105 / $0.30 per 1M tokens。HF repo 名稱為 `NemoChonk-Flash-422B-A24B-Preview` 與 `NemoChonk-Nano-95B-A7B-Preview` | [Mistral vLLM fork](https://github.com/mistral/Mistral5-NemoChonk-Preview)、[Mistral Legal Center](https://legal.mistral.ai/ai-governance/models/mistral-5-flash/)、[VentureBeat](https://venturebeat.com/technology/mistral-5-surprises-with-nano-and-flash-models-that-outperform-its-prior-flagship-at-1-11-to-2-5-the-size-and-nano-runs-on-a-single-gpu)、[Technspire](https://technspire.com/en/blog/mistral-5-is-open-weight-until-the-group-earns-1-billion) |
| Meta Muse Glimmer 1.5，2026-12-18 | 約 29.6B dense（含 vision encoder）/ Apache 2.0 / 1M+ | 多模態，主打本機 coding 與 agent。提供 BF16、INT4、NVFP4（適用 Blackwell）權重與 DFlash-2 speculative drafter。model card 附 vLLM 與 SGLang 啟動指令，但未註明所需版本。Artificial Analysis 給 31 分（Index v5.1），稱為 50B 以下 open-weight 最高；model card 的 34 分是舊版 v5.0.2 | [Hugging Face model card](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)、[TestingCatalog](https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/) |
| Google EmbeddingGemma for Biomedicine，2026-12-17（台北時間約 12/18 凌晨前後） | 740M（文字 + 影像使用 440M）/ HAI-DEF Terms of Use（非 Apache，需同意條款）/ 8,192 | 醫學文字與影像 embedding，768 維，可截短為 512 或 256。官方自述在 27 項影像與臨床文字任務中有 26 項優於 MedSigLIP。不可使用 `float16`，會造成數值溢位 | [Hugging Face model card](https://huggingface.co/google/embeddinggemma-biomed)、[MarkTechPost](https://www.marktechpost.com/2026/12/18/google-deepmind-embeddinggemma-for-biomedicine-open-medical-embedding-model/) |

## 自架推論生態
- **Ollama v0.40.24（2026-12-18）**：新增 MolmoWeb2（2B / 4B / 9B / 27B browser agent），Clef 2 可在 Windows 與 Linux 執行，改善 OpenAI-compatible API 的 tool calling，並修正 Apple silicon 上 Qwen4 搭配 draft model 的 crash。另外，昨日報告所列 v0.40.23-rc4 已有正式版 v0.40.23，彙整站標示為 12/17。來源：[Releasebot（Ollama）](https://releasebot.io/updates/ollama)
- **llama.cpp b13411～b13435（12/18 上午產生的 24 小時彙整）**：b13433 加入 Aion Instruct 支援，b13435 新增 `--moe-cache-fit`；Mistral 5 的轉換與 MTP 支援仍在 PR 階段。依第三方彙整，GitHub releases 頁面本次未能讀取。來源：[agents-radar](https://github.com/kouweizhu/agents-radar/issues/1434)、[ai-radar](https://github.com/HuggerHustle/ai-radar/issues/517)
- vLLM、SGLang、TensorRT-LLM 在 PyPI 上無範圍內的新版本（12/19 07:05 查詢），最新仍為 vLLM 0.35.0（12/08）、SGLang 1.0.0（12/01）、TensorRT-LLM 1.4.0rc7（12/14，pre-release）。

## Benchmark 與排行榜
- **Artificial Analysis Intelligence Index v5.1（2026-12-19）**：以 FrontierPhysics 取代 CritPt v2，並更新 AutomationBench-AA 與 GDP.pdf。分數平均比 v5.0.2 低約 3 分，**兩版不能直接比較**。前三名為 Claude Fable 5.2（62）、GPT-6.3 Astra（61）、Gemini 4 Neon（59）；open-weight 為 Kimi K3.1 Pro（43）、DeepSeek V4.1 Flash 1214（38）、Mistral 5 Flash（37；發布時在舊版為 40）。來源：[Artificial Analysis](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1)
- **Arena（2026-12-18）**：Gemini 4 Helium（xHigh）加入 Agent Arena Index、Text Arena 與 Code Arena WebDev，changelog 未列分數。來源：[Arena changelog](https://arena.ai/company/leaderboard-changelog)

## 雲端平台上架
- **Microsoft Foundry 新增 Meta Muse 三款模型（2026-12-18，public preview）**：Muse Wonder（$4.00 / $20.00）、Muse Spark 1.3（$1.25 / $4.25）、Muse Ember 1.1（$0.07 / $0.35，皆為 per 1M tokens），部署類型為 Global Standard，未列區域。公告內文另有一處寫 generally available，與前言及價格表的 Public Preview 矛盾，此處採 preview。來源：[Microsoft Foundry Blog](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/announcing-availability-of-muse-models-from-meta-in-microsoft-foundry/4582214)
- Google Cloud 上架 Gemini Helium，見上方閉源模型表。
- Amazon Bedrock：未查到可確認日期在範圍內的模型上架或下架（AWS 官方公告頁本次未能讀取）。

## 對我的影響（自架 vLLM / 企業部署觀點）
- **Mistral 5 先評估、暫不進 production**：目前需使用 Mistral 的 vLLM fork（自稱 reference implementation，只驗證過 tensor parallelism），二手資料稱上游 PR 截至 12/18 尚未合併。硬體需求為 Nano 1×H100 / H200，Flash 8×H100、4×H200 或至少 2×B200。導入前先請法務確認 10 億美元營收與 MaaS 條款。來源：[Mistral vLLM fork](https://github.com/mistral/Mistral5-NemoChonk-Preview)、[Apidog](https://apidog.com/blog/run-mistral-5-nano-locally/)
- **Muse Glimmer 1.5 的授權較單純**：Apache 2.0 且已有 INT4 / NVFP4 權重，可列入 30B 級自架候選；先用現行 vLLM 實測能否載入，因官方未註明最低版本。
- **經企業 proxy 呼叫 Claude API 者**：請檢查 TLS 1.3 / P-384 支援與 certificate pinning，避免憑證更換後連線失敗。

```json
{"date":"2026-12-19","range":{"from":"2026-12-18","to":"2026-12-19"},"items":[
{"category":"closed","vendor":"Google","title":"Gemini Helium (gemini-helium) released at $1.50/$7.50 per 1M tokens","url":"https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium","importance":"high"},
{"category":"closed","vendor":"Meta","title":"Muse Realtime Voice API launched at $0.02 per minute","url":"https://aitokencost.dev/ai-api-price-changes/","importance":"low"},
{"category":"closed","vendor":"Anthropic","title":"Claude API TLS certificates moving to P-384 keys","url":"https://platform.claude.com/docs/en/release-notes/overview","importance":"medium"},
{"category":"closed","vendor":"xAI","title":"Grok 4.8 announced for next week (unconfirmed)","url":"https://dev.to/paullovelace/grok-48-ships-next-week-17-trillion-parameters-grok-49-in-january-and-a-36t-training-run-on-16co","importance":"low"},
{"category":"open","vendor":"Mistral","title":"Mistral 5 Flash (422B) and Nano (95B) open-weight previews","url":"https://github.com/mistral/Mistral5-NemoChonk-Preview","importance":"high"},
{"category":"open","vendor":"Meta","title":"Muse Glimmer 1.5 30B open weights under Apache 2.0","url":"https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B","importance":"high"},
{"category":"open","vendor":"Google","title":"EmbeddingGemma for Biomedicine embedding model","url":"https://huggingface.co/google/embeddinggemma-biomed","importance":"low"},
{"category":"inference","vendor":"Ollama","title":"Ollama v0.40.24 with MolmoWeb2 support and tool calling fixes","url":"https://releasebot.io/updates/ollama","importance":"medium"},
{"category":"inference","vendor":"llama.cpp","title":"llama.cpp builds b13411 to b13435","url":"https://github.com/kouweizhu/agents-radar/issues/1434","importance":"low"},
{"category":"benchmark","vendor":"Artificial Analysis","title":"Intelligence Index v5.1 released, scores about 3 points lower on average","url":"https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1","importance":"medium"},
{"category":"benchmark","vendor":"Arena","title":"Gemini 4 Helium (xHigh) added to Agent, Text and Code Arena WebDev","url":"https://arena.ai/company/leaderboard-changelog","importance":"low"},
{"category":"cloud","vendor":"Microsoft","title":"Meta Muse Wonder, Spark 1.3 and Ember 1.1 in Foundry public preview","url":"https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/announcing-availability-of-muse-models-from-meta-in-microsoft-foundry/4582214","importance":"medium"}
]}
```
