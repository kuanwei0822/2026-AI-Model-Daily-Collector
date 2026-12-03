# 每日模型情報 — 2026-12-04
> 涵蓋範圍：2026-12-03 ~ 2026-12-04

## TL;DR
- Mistral AI 發表 Crashtral：用於汽車碰撞模擬的 physics AI 模型（報導指約 1.5B 參數），可在數秒內預測正面撞擊形變，不是通用 LLM
- Google Gemini API：`gemini-omni-1.1-flash` 依 11/5 公告自 12/3 起自動導向 `gemini-omni-1.2-flash`，仍呼叫舊 ID 的程式請確認行為
- 過去 24 小時沒有經官方確認的新 open-weight LLM 釋出，也沒有 vLLM 新版本；NVIDIA Nemotron 4 系列、AWS Ergo 等皆為 12/1–12/2 發布（不在本期範圍內）

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Mistral AI | Crashtral（Mistral Crash Dynamics） | 汽車碰撞模擬用的 physics foundation model，以 Transformer 架構預測整車撞擊形變，數秒內完成；報導指約 1.5B 參數；權重與授權未確認 | https://mistral.ai/news/mistral-crash-dynamics/ 、 https://qz.com/mistral-crashtral-physics-ai-car-crash-simulation-120326 |
| Google | `gemini-omni-1.1-flash` 自動導向 | 依 2026-11-05 公告，自 2026-12-03 起改導向 `gemini-omni-1.2-flash`（屬 deprecation 生效；本項依第三方彙整，未讀到官方 changelog 原文） | https://releasebot.io/updates/google/gemini-api 、 https://ai.google.dev/gemini-api/docs/changelog |
| OpenAI | API Health alerts | 12/3 API changelog 新增 Health alerts：指標超過門檻或事件發生時，透過已設定的通道通知；無模型、價格或 deprecation 異動 | https://developers.openai.com/api/docs/changelog |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| 無重大更新 | — | 過去 24 小時沒有經官方確認的新權重釋出 | — |

## 自架推論生態
- PyTorch TorchCodec 1.0 stable（12/3，日期依 Communeify 彙整）：PyTorch 的影音解碼層，vLLM、SGLang 的多模態輸入會用到。來源：https://pytorch.org/blog/torchcodec-1-0-the-media-layer-of-pytorch/ 、 https://www.communeify.com/en/blog/ai-daily-2026-12-03/
- vLLM、SGLang、llama.cpp、Ollama、TensorRT-LLM：本期無重大 release（vLLM 最新版 v0.34.0 約於 11 月中旬發布，不在範圍內）

## Benchmark 與排行榜
- 無重大更新

## 雲端平台上架
- 無重大更新（AWS re:Invent 的 Ergo、Bedrock Gateway 等於 12/1–12/2 發布，不在本期範圍內；OpenAI GPT-6.2 Cyber 經 Amazon Bedrock 提供的狀態各來源說法不一，未證實）

## 對我的影響（自架 vLLM / 企業部署觀點）
- 若有程式仍呼叫 `gemini-omni-1.1-flash`，12/3 起實際回應已改由 1.2-flash 產生，回歸測試的基準可能改變
- 本期沒有需要立即評估或升級的 open-weight 模型與推論框架版本

```json
{"date":"2026-12-04","range":{"from":"2026-12-03","to":"2026-12-04"},"items":[{"category":"closed","vendor":"Mistral AI","title":"Crashtral physics AI model for automotive crash simulation","url":"https://mistral.ai/news/mistral-crash-dynamics/","importance":"medium"},{"category":"closed","vendor":"Google","title":"gemini-omni-1.1-flash auto-routed to gemini-omni-1.2-flash","url":"https://ai.google.dev/gemini-api/docs/changelog","importance":"medium"},{"category":"closed","vendor":"OpenAI","title":"API Health alerts","url":"https://developers.openai.com/api/docs/changelog","importance":"low"},{"category":"inference","vendor":"PyTorch","title":"TorchCodec 1.0 stable","url":"https://pytorch.org/blog/torchcodec-1-0-the-media-layer-of-pytorch/","importance":"low"}]}
```
