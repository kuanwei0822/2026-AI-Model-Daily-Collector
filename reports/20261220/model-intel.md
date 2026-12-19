# 每日模型情報 — 2026-12-20
> 涵蓋範圍：2026-12-19 ~ 2026-12-20

## TL;DR
- Mistral 5 Flash / Nano 的支援已合併進 vLLM 上游 `main`（PR #75326，NVIDIA GPU），但 PyPI 最新版仍是 12/08 的 0.35.0，尚無包含此支援的正式版；llama.cpp 自 b13465 起也已納入
- SGLang 1.0.1 於 12/19 發布，相依的 PyTorch 由 2.14.1 升至 2.15.0；依 12/18 的資料，Mistral 5 支援當時仍是未合併的 PR
- 本日未查到新的旗艦模型發布；補收昨日漏列的 OpenAI GPT-Live-1.2（語音加即時視訊，每分鐘 $0.05 起）

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| OpenAI | GPT-Live-1.2，2026-12-18（來源標示日期，未附時刻；昨日報告漏列，於此補收） | model ID `gpt-live-1.2`，endpoint `v1/live/sessions`，full-duplex 語音並新增即時視訊。每分鐘計價、按秒計費：語音 $0.05，分享視訊時再加 $0.02（合計 $0.07），standby $0.02；backend model 與 tools 另計。二手資料稱 OpenAI 未公布 context window、session 長度上限與 rate limit。**EU data residency 說法不一**：一個來源稱 endpoint 已涵蓋歐洲，另一個稱 residency 表格尚未列出 1.2。以上皆為二手來源，OpenAI 公告本次未讀取 | [AgentPedia](https://agentpedia.codes/blog/gpt-live-1-2-guide)、[i-SCOOP](https://www.i-scoop.eu/gpt-live-1-2/)、[beri.net](https://www.beri.net/article/openai-gpt-live-1-2-full-duplex-video-0-07-per-minute-0-02-standby-chatgpt-enterprise-default-voice-api-store-zdr-video-limits-voice-agent-pilot-checklist) |

## 開源 / Open-weight
無重大更新（未查到可確認日期在範圍內的新權重釋出）。

## 自架推論生態
- **vLLM：Mistral 5（NemoChonk）支援已合併進上游 `main`（2026-12-19 的 issue 與報導確認）**：PR #75326 加入 NVIDIA GPU 支援。確切合併時間未查到（12/18 的文章仍稱未合併）。AMD 方面，該 PR 只跑過 unit test，MI300X / MI325X 支援仍是 open 的 feature request。PyPI 最新版為 0.35.0（12/08），早於此合併。來源：[vLLM issue #75802](https://github.com/vllm-project/vllm/issues/75802)、[AlphaSignal](https://alphasignal.ai/news/mistral-s-nemochonk-models-hit-vllm-with-1m-token-context-on-one-gpu)
- **SGLang 1.0.1（PyPI 上傳時間 2026-12-19 11:00 台北）**：比對 1.0.0 的 PyPI metadata，PyTorch 由 2.14.1 升至 2.15.0，sglang-kernel 由 0.4.11 升至 0.4.12，xgrammar 由 0.2.7 升至 0.2.9。release notes 本次未能讀取，功能變更與新模型支援未確認。Mistral 5 的兩個 PR（#59277、#59290）截至 12/18 尚未合併。來源：[PyPI](https://pypi.org/project/sglang/)、[OrcaRouter](https://www.orcarouter.ai/blog/mistral-5-nemochonk-sglang-support-leak)
- **llama.cpp b13465～b13491（b13465 發布於 2026-12-19 00:37 台北）**：依二手來源，b13465 是第一個包含 Mistral 5 Nano / Flash 支援（PR #35028）的 release，標為 Latest 的 v1.2.0 則不含。其他變更包括 ggml-hip device code 預設壓縮與 Jinja `dictsort` 修正。來源：[AQ Score](https://aq-score.com/blog/mistral-5-nano-run-locally-llama-cpp-ollama-gguf)、[ai-radar](https://github.com/HuggerHustle/ai-radar/issues/526)、[agents-radar](https://github.com/kouweizhu/agents-radar/issues/1450)
- **Ollama v0.40.25（2026-12-19）**：版本彙整站已列出不帶 rc 標記的 0.40.25，但未附 release notes。以下內容取自同日的 v0.40.25-rc0：mlxrunner（MLX）加入 Mistral 5，新增 muse-glimmer-1.5，llama.cpp 更新至 b13494，headless Linux 登入時不再開啟瀏覽器。來源：[mise-versions](https://mise-versions.jdx.dev/tools/ollama)、[What's New](https://whatsnew.fyi/product/ollama/releases/v0.40.25-rc0)
- TensorRT-LLM 在 PyPI 上無範圍內的新版本（12/20 07:11 查詢），最新仍為 1.4.0rc7（12/14，pre-release）。

## Benchmark 與排行榜
- 無重大更新（Arena changelog 只讀到 10 月的舊快照，Artificial Analysis 與 SWE-bench 官方頁本次未能讀取，無法排除有變動）。

## 雲端平台上架
- 無重大更新（AWS What's New 總覽、Google Cloud release notes、Microsoft Foundry Blog 本次未能讀取，無法排除有變動）。
- 日期澄清，不計入項目：近日有媒體報導 GLM 5.4 登上 Amazon Bedrock，但 AWS 公告日期為 12/04，12/18 的是後續 blog 文章。來源：[AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/)、[RuntimeWire](https://runtimewire.com/article/amazon-bedrock-adds-glm-5-4-but-requires-cross-region-inference)

## 對我的影響（自架 vLLM / 企業部署觀點）
- **更新昨日對 Mistral 5 的判斷**：NVIDIA 環境已不必只依賴 Mistral 的 vLLM fork，可用上游 `main` 在測試環境評估；production 建議等包含 PR #75326 的正式版。昨日提到的 10 億美元營收與 MaaS 授權限制仍需法務確認。
- **升級 SGLang 1.0.1 前先驗證環境**：PyTorch 換到 2.15.0，自訂 image、CUDA driver 與自行編譯的 extension 需重新測試。

```json
{"date":"2026-12-20","range":{"from":"2026-12-19","to":"2026-12-20"},"items":[
{"category":"closed","vendor":"OpenAI","title":"GPT-Live-1.2 voice model with full-duplex video, from $0.05 per minute","url":"https://agentpedia.codes/blog/gpt-live-1-2-guide","importance":"medium"},
{"category":"inference","vendor":"vLLM","title":"Mistral 5 (NemoChonk) support merged into upstream main (PR #75326)","url":"https://github.com/vllm-project/vllm/issues/75802","importance":"high"},
{"category":"inference","vendor":"SGLang","title":"SGLang 1.0.1 released, moves to PyTorch 2.15.0","url":"https://pypi.org/project/sglang/","importance":"medium"},
{"category":"inference","vendor":"llama.cpp","title":"llama.cpp builds b13465 to b13491, first with Mistral 5 support","url":"https://aq-score.com/blog/mistral-5-nano-run-locally-llama-cpp-ollama-gguf","importance":"medium"},
{"category":"inference","vendor":"Ollama","title":"Ollama v0.40.25 with Mistral 5 on MLX and Muse Glimmer 1.5","url":"https://mise-versions.jdx.dev/tools/ollama","importance":"medium"}
]}
```
