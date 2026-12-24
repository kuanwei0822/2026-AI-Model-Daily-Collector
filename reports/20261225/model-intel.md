# 每日模型情報 — 2026-12-25
> 涵蓋範圍：2026-12-24 ~ 2026-12-25

## TL;DR
- Tencent Hunyuan 於 12/24 釋出 open-weight 模型 Hy4.1 flash：MoE 架構、每 token 約 12B active、1M context、自訂授權（tencent-hy-license）；總參數數字各來源不一致，請以官方 model card 為準。
- Pulse Labs 釋出 Caspian OCR Mini（12/24，台北時間）：CPU 可跑的輕量 OCR，SDK 採 Apache 2.0，權重採自訂授權。
- 過去 24 小時（聖誕節前後）閉源 API、benchmark、雲端平台都沒有查到有明確日期的重大更新。

## 閉源模型與 API
無重大更新

| 廠商 | 項目 | 重點 | 來源 |
|---|---|---|---|
| — | 無重大更新 | — | — |

## 開源 / Open-weight
| 模型 | 參數 / 授權 / Context | 重點 | 來源 |
|---|---|---|---|
| Tencent Hunyuan Hy4.1 flash（`hy4-1-flash-20261224`） | MoE，每 token 約 12B active（含 Engram 模組與 ViT；總參數 220B 或 155.5B base + 63.5B Engram，兩種說法，未證實）/ tencent-hy-license（非 Apache/MIT）/ 1,048,576 tokens | 2026-12-24 04:58 UTC 發布；圖片＋文字輸入、文字輸出；另有 INT4 版本；是 11 月 Hy4 flash 的後繼版本 | [GitHub](https://github.com/Tencent-Hunyuan/Hy4.1-flash)、[newaimodels 發布紀錄](https://newaimodels.org/releases/2026-12) |
| Pulse Labs Caspian OCR Mini | 啟動約 12.39 MB / SDK、CLI 採 Apache 2.0，權重採 Pulse Open-Weights Model License v1.2 / 不適用 | 2026-12-23 23:56 UTC（台北 12/24）發布；包含 detector、router 和 4 個 recognizer（拉丁印刷體、手寫、CJK 等）；4 核 CPU 中位數每頁 443 ms | [技術報告](https://engineering.runpulse.com/caspian-ocr-mini)、[newaimodels 發布紀錄](https://newaimodels.org/releases/2026-12) |

## 自架推論生態
- 無重大更新（vLLM 官方 blog 最新文章是 12/23 的 GLM-5.4 Day-0 支援，在本次範圍之前；最新 release 仍是 12/08 的 v0.35.0）

## Benchmark 與排行榜
- 無重大更新

## 雲端平台上架
- 無重大更新

## 對我的影響（自架 vLLM / 企業部署觀點）
- Hy4.1 flash 每 token 約 12B active、1M context，前一代 Hy4 flash 已在 vLLM v0.35.0 支援清單；導入前要確認 vLLM 是否支援 4.1 的新架構（Engram、內建 DFly2.1），以及 tencent-hy-license 對企業商用的限制。
- Caspian OCR Mini 是可以純 CPU 部署的文件前處理選項；權重採非 OSI 授權，企業使用前要看授權條款。

```json
{"date":"2026-12-25","range":{"from":"2026-12-24","to":"2026-12-25"},"items":[{"category":"open","vendor":"Tencent Hunyuan","title":"Hy4.1 flash open-weight release (1M context, ~12B active MoE)","url":"https://github.com/Tencent-Hunyuan/Hy4.1-flash","importance":"high"},{"category":"open","vendor":"Pulse Labs","title":"Caspian OCR Mini open-weight CPU OCR model","url":"https://engineering.runpulse.com/caspian-ocr-mini","importance":"low"}]}
```
