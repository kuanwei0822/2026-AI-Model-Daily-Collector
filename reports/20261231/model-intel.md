# 每日模型情報 — 2026-12-31
> 涵蓋範圍：2026-12-30 ~ 2026-12-31

## TL;DR
- Alibaba Model Studio 自 12/30 起停止新購 `qwen-max`、`qwen-plus`、`qwen-flash`、`qwen-long` 等舊版 mainline 模型，預計 2027-03-01（UTC+8）下架。
- Alibaba 新影像模型 Qwen-Image-3.5 上線 API（文生圖 + 多參考圖編輯，最高 2048x2048），並已進入 LMArena Image Edit 排行榜；目前未見 Alibaba 官方發布頁。
- 年末假期期間，開源權重、自架推論、雲端平台在本時段皆無重大更新。

## 閉源模型與 API
| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| Alibaba (Qwen) | 舊版 mainline 模型停售 / 下架排程 | 官方下架政策頁列出：預計 2027-03-01 下架的模型自 2026-12-30 起停止新購，含 `qwen-max`、`qwen-plus`（及 `qwen-plus-latest`、各日期 snapshot）、`qwen-flash`、`qwen-long` 等；官方未指定一對一替代模型，建議先測試替代模型再切換 | [Model Studio 下架政策](https://www.alibabacloud.com/help/en/model-studio/model-depreciation)、[Implicator LLM Meter](https://www.implicator.ai/llm-meter-week-of-dec-30-2026/) |
| Alibaba (Qwen) | Qwen-Image-3.5 | 影像生成 / 編輯模型，最多 10 張參考圖、最高 2048x2048、支援透明背景與多語文字渲染；LLM Gateway 標價約 $0.012/張（1K）、$0.024/張（2K）。發布日期來自第三方聚合站（12/30），Alibaba 官方 release notes 尚未列出 | [LLM Gateway 模型頁](https://llmgateway.io/models/qwen-image-3.5)、[LMArena changelog](https://arena.ai/company/leaderboard-changelog/) |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| — | — | 無重大更新 | — |

## 自架推論生態
- 無重大更新

## Benchmark 與排行榜
- 無重大更新（Qwen-Image-3.5 加入 LMArena Image Edit 排行榜，已併入上方閉源項目）

## 雲端平台上架
- 無重大更新

## 對我的影響（自架 vLLM / 企業部署觀點）
- 若有服務透過 Alibaba Model Studio 呼叫 `qwen-max` / `qwen-plus` / `qwen-flash` / `qwen-long`（含 `-latest` alias），需在 2027-03-01 前完成替代模型評估與切換；新帳號 / 新購已無法取得這些模型。
- 對自架 vLLM 而言，停售的是 API 服務端模型；若要降低對雲端 alias 變動的依賴，可評估改用已釋出權重的 Qwen open-weight 版本自架。

```json
{"date":"2026-12-31","range":{"from":"2026-12-30","to":"2026-12-31"},"items":[{"category":"closed","vendor":"Alibaba","title":"Model Studio stops new purchases of qwen-max/qwen-plus/qwen-flash/qwen-long on 2026-12-30; planned offline 2027-03-01","url":"https://www.alibabacloud.com/help/en/model-studio/model-depreciation","importance":"high"},{"category":"closed","vendor":"Alibaba","title":"Qwen-Image-3.5 image generation/editing model available via API","url":"https://llmgateway.io/models/qwen-image-3.5","importance":"medium"}]}
```
