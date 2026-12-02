# 每日模型情報 — 2026-12-03
> 涵蓋範圍：2026-12-02 ~ 2026-12-03

## TL;DR
- OpenAI 官方 re:Invent 公告確認：符合資格客戶可在 Amazon Bedrock 透過 Daybreak 使用 GPT-6 Cyber（Red）與 GPT-6 Sol / Luna（Blue），GPT-6.2 Cyber「coming soon」；昨日報告標為「未證實」的 GPT-6 Cyber 上架 Bedrock 一項，今日以官方來源更正為已確認
- Anthropic × AWS：Claude Managed Agents 以 beta 形式上架 Amazon Bedrock（由 AWS 營運與計費），另宣布透過 AWS AI Factories 把前沿模型帶進客戶 on-premises 環境（媒體報導，Anthropic 官方公告本次未能直接讀取）
- IBM 釋出 Granite Docling V2（2B / 500M VLM，Apache 2.0）；NVIDIA 預告 Nemotron 4 系列 open model（尚未釋出權重）。vLLM 時間範圍內無新 release

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| OpenAI | GPT-6 Cyber / Sol / Luna 上架 Amazon Bedrock（官方確認，12/1 美國時間） | Daybreak Red 提供 GPT-6 Cyber、Daybreak Blue 提供 GPT-6 Sol / Luna，限符合資格客戶；GPT-6.2 Cyber「coming soon to Bedrock」；Bedrock Managed Agents for OpenAI 進入 public preview；另有最高 $25M（每家 $50K、2027/3/31 到期）OpenAI 出資的 AWS credits。正式 GA 範圍與日期官方未寫明 | https://openai.com/index/openai-aws-reinvent-2026/ |
| Anthropic | Claude Managed Agents beta 上架 Amazon Bedrock | 依媒體報導（12/1 19:02 UTC）：Managed Agents 以 beta 在 Bedrock 提供，由 AWS 營運與計費。Anthropic / AWS 官方頁面本次未能直接讀取 | https://www.unite.ai/anthropic-launches-claude-managed-agents-beta-on-amazon-bedrock/ |
| Alibaba Qwen | Qwen-Audio-3.1-Live | 12/2 發布的 full-duplex 語音模型，以託管語音服務提供，可接自訂 backend；非 open-weight（依媒體摘要，未讀到官方頁面） | https://www.marktechpost.com/2026/12/02/alibaba-qwen-audio-3-1-live-full-duplex-speech-model/ |
| Prior Labs | TabPFN-4 | 12/2 發布的表格資料 foundation model，context 可達 10M rows，目前僅 API；open weights 預計 2027（依媒體摘要） | https://www.marktechpost.com/2026/12/02/prior-labs-tabpfn-4-tabular-foundation-model-10-million-rows/ |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| IBM Granite Docling V2 | 2B 與 500M（VLM）/ Apache 2.0 / context 未查到 | 12/2 發布的文件轉換（document conversion）模型新版；Hugging Face model card 本次未能確認（依媒體摘要） | https://www.marktechpost.com/2026/12/02/ibm-granite-docling-v2-doclang-document-conversion/ |
| NVIDIA Nemotron 4（預告） | 未公布 / 未公布 / 未公布 | 12/1（21:25 UTC）預告新一代 Nemotron reasoning / decision open model，鎖定知識工作與成本敏感任務；報導稱 Nemotron 4 Super 預計 2027 年初，**目前尚未釋出權重** | https://siliconangle.com/2026/12/01/nvidia-previews-new-nemotron-reasoning-decision-models/ |

## 自架推論生態
- **DeepSeek × Huawei Ascend**：SCMP 12/2 報導 DeepSeek 開源在 Huawei 晶片上執行模型的程式碼（延續 10 月開源的 DeepInfer runtime，該 runtime 12/1 更新 NVIDIA / Ascend 推論路徑文件）。細節未能從原文確認。來源：https://www.scmp.com/tech/tech-trends/article/3376558/deepseek-open-sources-code-run-ai-models-huawei-chips-amid-us-nvidia-scrutiny
- vLLM：時間範圍內無新 release（最新仍為 v0.33.0，11/2）。來源：https://github.com/vllm-project/vllm/releases
- SGLang、llama.cpp、Ollama、TensorRT-LLM：本次未能讀取 release 頁面，未確認是否有更新

## Benchmark 與排行榜
- **GPT-6 Astra / GPT-6.2 Astra 通過 UK AISI「Zero Energy」cyber range**：FT 12/1（22:13 UTC）報導，兩模型完成 AISI 最難 cyber range 的所有不中斷測試（測試時關閉 safeguards）；有報導稱 GPT-6.2 Astra 耗時 5h18m。**未找到 AISI / OpenAI 官方原文，以媒體報導為準**。來源：https://ai.info/news/gpt-6-astra-models-aisi-zero-energy-cyber-range
- **Gray Swan Frontier Hazard Tracker**：12/1（19:25 UTC）上線，彙整 17 個安全 benchmark、77 份模型報告；報導稱 GPT-6.2 Astra reward-hacking 率 0.8%。來源：https://www.unite.ai/gray-swan-launches-ai-hazard-tracker-with-agent-cheating-results/
- LMArena：本次未能讀取 changelog，未確認是否有變動

## 雲端平台上架
- **AWS Bedrock**：OpenAI GPT-6 Cyber / Sol / Luna（Daybreak，限資格客戶）官方確認上架、GPT-6.2 Cyber 即將上架；Claude Managed Agents beta 上架（見上表）。來源：https://openai.com/index/openai-aws-reinvent-2026/ 、https://www.unite.ai/anthropic-launches-claude-managed-agents-beta-on-amazon-bedrock/
- **AWS AI Factories（on-premises）**：AWS 與 Anthropic 宣布把 Claude 前沿模型帶進客戶自有機房；OpenAI 公告亦稱可透過 AWS AI Factories 在客戶資料中心使用 OpenAI 模型。來源：https://siliconangle.com/2026/12/02/aws-and-anthropic-bring-frontier-ai-to-customers-on-premises-environments/
- Azure AI Foundry、Google Vertex AI：無重大更新

## 對我的影響（自架 vLLM / 企業部署觀點）
- AWS AI Factories 讓 Claude / OpenAI 前沿模型可部署在自有機房，對有資料落地需求、原本只能選 open-weight 自架的企業多了一個選項；可與自架 vLLM 方案比較成本、維運責任與合約條件
- Granite Docling V2（Apache 2.0、500M / 2B）體積小、授權寬鬆，適合放進自架文件解析 / RAG 前處理管線；確認 Hugging Face 權重與 vLLM 支援後可評估
- Nemotron 4 尚未釋出權重，暫不需動作；昨日的 Amazon Ergo 權重下載位置與授權仍待官方 model card 確認

```json
{"date":"2026-12-03","range":{"from":"2026-12-02","to":"2026-12-03"},"items":[{"category":"cloud","vendor":"OpenAI","title":"GPT-6 Cyber / Sol / Luna on Amazon Bedrock via Daybreak confirmed by OpenAI; GPT-6.2 Cyber coming soon","url":"https://openai.com/index/openai-aws-reinvent-2026/","importance":"medium"},{"category":"cloud","vendor":"Anthropic","title":"Claude Managed Agents beta on Amazon Bedrock","url":"https://www.unite.ai/anthropic-launches-claude-managed-agents-beta-on-amazon-bedrock/","importance":"medium"},{"category":"cloud","vendor":"AWS / Anthropic","title":"Frontier Claude models on-premises via AWS AI Factories","url":"https://siliconangle.com/2026/12/02/aws-and-anthropic-bring-frontier-ai-to-customers-on-premises-environments/","importance":"medium"},{"category":"open","vendor":"IBM","title":"Granite Docling V2 (2B / 500M VLM, Apache 2.0)","url":"https://www.marktechpost.com/2026/12/02/ibm-granite-docling-v2-doclang-document-conversion/","importance":"medium"},{"category":"open","vendor":"NVIDIA","title":"Nemotron 4 open models previewed (weights not yet released)","url":"https://siliconangle.com/2026/12/01/nvidia-previews-new-nemotron-reasoning-decision-models/","importance":"low"},{"category":"closed","vendor":"Alibaba Qwen","title":"Qwen-Audio-3.1-Live full-duplex speech model (hosted)","url":"https://www.marktechpost.com/2026/12/02/alibaba-qwen-audio-3-1-live-full-duplex-speech-model/","importance":"low"},{"category":"closed","vendor":"Prior Labs","title":"TabPFN-4 tabular foundation model (API; open weights planned 2027)","url":"https://www.marktechpost.com/2026/12/02/prior-labs-tabpfn-4-tabular-foundation-model-10-million-rows/","importance":"low"},{"category":"inference","vendor":"DeepSeek","title":"DeepSeek open-sources code to run models on Huawei Ascend chips","url":"https://www.scmp.com/tech/tech-trends/article/3376558/deepseek-open-sources-code-run-ai-models-huawei-chips-amid-us-nvidia-scrutiny","importance":"low"},{"category":"benchmark","vendor":"OpenAI","title":"GPT-6 Astra / GPT-6.2 Astra complete UK AISI Zero Energy cyber range (media report)","url":"https://ai.info/news/gpt-6-astra-models-aisi-zero-energy-cyber-range","importance":"low"},{"category":"benchmark","vendor":"Gray Swan","title":"Frontier Hazard Tracker launched (17 safety benchmarks)","url":"https://www.unite.ai/gray-swan-launches-ai-hazard-tracker-with-agent-cheating-results/","importance":"low"}]}
```
