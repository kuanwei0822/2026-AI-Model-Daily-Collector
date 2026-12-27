# 每日模型情報 — 2026-12-28
> 涵蓋範圍：2026-12-25 ~ 2026-12-28（週一，涵蓋過去 72 小時）

## TL;DR
- InclusionAI（螞蟻集團）釋出 **Ling-3.3-flash**：560B MoE / 25B active、MIT 授權、原生多模態（文字／圖片／影片輸入），官方附 vLLM 與 SGLang 部署方式，並提供 FP8 權重；DeepInfra 已上線 API（$0.30 / $0.90 per 1M tokens）。
- Google DeepMind 12/27 宣布為 Gemini（Carbon、Neon）推出專用的密碼分析防護，並將更新 Generative AI Prohibited Use Policy；屬政策／安全面更新，非新模型。
- 年末假期週，閉源廠商、自架推論框架與雲端平台在範圍內皆無重大更新。

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Google DeepMind | Gemini 密碼分析防護（2026-12-27） | 開始在 Gemini Carbon 與 Neon 上推出限制協助破解廣泛使用的加密演算法的防護，並將更新 Prohibited Use Policy；無新模型規格、價格或 API 變更（來源為第三方報導，官方原文未能讀取） | https://casrai.org/news/google-gemini-cryptanalysis-safeguards-2026 |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| inclusionAI/Ling-3.3-flash（2026-12-25） | 560B total / 25B active MoE（72 層、512 routed experts、8 activated）；MIT；model card 寫 1M context，DeepInfra 標示 262,144 | 原生多模態（text / image / video in）；權重含 BF16 與 FP8（F8_E4M3）；官方提供 SGLang docker image 與 vLLM recipe（`--tool-call-parser ling3`）；DeepInfra API $0.30 input / $0.90 output / $0.06 cached per 1M tokens | https://huggingface.co/inclusionAI/Ling-3.3-flash ・ https://deepinfra.com/inclusionAI/Ling-3.3-flash |
| valendra/sherryomni-1.0（2026-12-25） | 14.95M 可訓練 speech-interface 參數，底座為凍結的 Qwen4-35B-A3B；MIT（上游 Apache 2.0）；32K | Speech-to-speech，音訊直接送入 LLM 不經轉錄；支援 function calling；vLLM-Omni / SGLang-Omni 整合仍為未 merge 的 PR；benchmark 為自報 | https://huggingface.co/valendra/sherryomni-1.0 |

## 自架推論生態
- 無重大更新：範圍內未查到 vLLM、SGLang、llama.cpp、Ollama、TensorRT-LLM 的正式 release。
- 新模型支援：Ling-3.3-flash model card 提供 SGLang（`lmsysorg/sglang:ling-3.3-flash`）與 vLLM 部署指引，並附 FP8 權重；社群量化版本已有多個衍生模型（https://huggingface.co/inclusionAI/Ling-3.3-flash）。

## Benchmark 與排行榜
- 無重大更新（LMArena changelog 等未查到範圍內的變動）。

## 雲端平台上架
- 無重大更新（AWS Bedrock、Azure AI Foundry、Google Vertex AI 在範圍內未查到新增或下架公告）。

## 對我的影響（自架 vLLM / 企業部署觀點）
- Ling-3.3-flash 是 MIT 授權、可商用的大型多模態 MoE，官方提供 vLLM recipe 與 FP8 權重；25B active 推論成本可控，但 560B 總參數在 FP8 下權重約需 560GB 以上 VRAM（如 8×H200 等級），適合作為多模態自架候選評估。
- Context 長度官方（1M）與 DeepInfra（262K）不一致，自架時須確認 `max_model_len` 與實際 KV cache 預算。

```json
{"date":"2026-12-28","range":{"from":"2026-12-25","to":"2026-12-28"},"items":[{"category":"open","vendor":"InclusionAI (Ant Group)","title":"Ling-3.3-flash 560B MoE (25B active) open weights, MIT","url":"https://huggingface.co/inclusionAI/Ling-3.3-flash","importance":"high"},{"category":"open","vendor":"Valendra Tech","title":"SherryOmni 1.0 speech-to-speech on Qwen4-35B-A3B","url":"https://huggingface.co/valendra/sherryomni-1.0","importance":"low"},{"category":"closed","vendor":"Google DeepMind","title":"Gemini cryptanalysis safeguards for Carbon and Neon","url":"https://casrai.org/news/google-gemini-cryptanalysis-safeguards-2026","importance":"medium"},{"category":"inference","vendor":"InclusionAI","title":"Ling-3.3-flash vLLM / SGLang deployment recipes and FP8 weights","url":"https://huggingface.co/inclusionAI/Ling-3.3-flash","importance":"medium"}]}
```
