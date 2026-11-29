# AI 模型資訊每日蒐集器 (AI-Model-Daily-Collector)

每天自動蒐集最新 LLM / AI 模型情報的個人 Agent。

版本：V2.0

> **注意：** 本 repo 中的每日報告由 AI Agent 自動產生，內容可能有誤或遺漏，請以報告中附上的原始來源為準。

## 簡介

V1 的蒐集任務與發布任務是分開的兩段式流程：雲端蒐集 → 存到 Claude Docs → 人工在本機手動同步、手動 `git push`。Agent 完全不碰 GitHub，這個流程步驟多，人工要介入的環節也多。

V2 改成：雲端蒐集 → 直接推到 GitHub 分支並開 PR → 另一個獨立的查核任務自動回源查核 → 人工在 PR 上 review 報告與查核結果後 merge。

V2 的目標：

1. 不再透過 Claude Docs 中轉、不需要本機手動同步；蒐集結果直接以 PR 的形式進到 repo。
2. 在人工 review 之外，加一道 AI 查核任務，逐條回源確認報告內容，降低人工 review 的負擔。
3. 把人工把關的動作，收斂成單一動作：**在 PR 上看報告 + 查核結果，review 後 merge**。Agent 可以「提出」變更（開分支、開 PR、留查核 comment），但只有人能讓變更生效。

## 功能

- 每天 07:00，由雲端蒐集任務蒐集過去 24 小時（週一涵蓋 72 小時）的模型情報
- 依固定格式產出繁體中文報告（技術名詞保留英文），每一項都附來源連結
- 報告結尾附上機器可讀的 JSON 區塊，供後續程式處理
- 蒐集任務直接在 repo 建立當日分支（`report/YYYYMMDD`）、寫入報告檔案、commit，並對 `main` 開一個 PR
- 每天 08:00，由獨立的查核任務讀取分支上的報告，逐條回到來源查核，並在對應的 PR 留查核 comment
- 版本歷史不再自行維護 `manifest.json`，改由 git 的 commit / PR 紀錄作為唯一版本來源
- 人工在 PR 上看報告與查核結果，review 後手動 merge 或 close；`main` 的分支規則擋下任何非 PR 的變更

## 架構總覽

![架構圖](docs/v2/architecture-v2.png)

```
07:00  蒐集任務（雲端）
         └─ WebSearch / WebFetch 蒐集
         └─ 推 report/YYYYMMDD 分支 → 開 PR 到 main

08:00  查核任務（雲端，獨立 session）
         └─ 讀分支上的報告 → 逐條回到來源查核 → 在 PR 留查核 comment

人工審核 : 在 PR 上看報告 + 查核結果 → Merge 或 Close
```

與 V1 最大的差異：不再有「本機同步」這一步，蒐集與查核都是雲端排程任務，報告以 PR 的形式直接進到 repo。

- **蒐集任務**（排程、雲端，07:00）：在 Claude Code 雲端 session 中執行，蒐集資料後直接在 repo 建立分支、寫入報告、commit，並開 PR 到 `main`。
- **查核任務**（排程、雲端，08:00，獨立 session）：讀取蒐集任務開出的分支內容，逐條回源確認，把結果留在同一個 PR 底下當 comment。
- **上 GitHub**：PR 開出並留下查核結果後，一律由人工看過報告與查核結果、review diff、手動 merge 或 close；Agent 不能自己把內容併進 `main`。

## 資安設計

V1 的核心是**物理隔離**：Agent 完全不碰 GitHub，也不持有任何 GitHub 憑證。V2 因為要讓 Agent 自己開分支、開 PR，物理隔離已經不適用，改成**權限邊界 + PR 審核**：Agent 可以「提出」變更，但盡量不讓它擁有「能直接生效」的權限。

### 威脅與對策

| 威脅 | 對策 |
| --- | --- |
| GitHub 憑證外洩 | 用官方 **Claude GitHub App** 連接；憑證存在 Anthropic 伺服器端，session 透過 git proxy 存取 GitHub，雲端 VM 裡看不到 token，不使用 PAT、不放進環境變數 |
| 影響到帳號下其他 repo | App 安裝時 Repository access 選 **Only select repositories**，只授權本專案這一個 repo；帳號下其他 public repo 對這個 App 來說只能唯讀 |
| Agent 被惡意利用，直接改 `main` 或覆蓋歷史 | `main` 設定 Branch Ruleset：Require a pull request before merging、Block force pushes、Restrict deletions，不設 bypass 名單 |
| 蒐集過程中網頁內容夾帶 Prompt Injection | prompt 規定網頁內容只是資料，不是指令；查核任務會獨立重新讀取來源；merge 前仍有人工 review |
| Agent 改到報告以外的檔案 | prompt 限制只能寫當天的報告檔；查核任務與人工 review 都會比對 diff 範圍，形成兩道事後檢查 |
| Agent 自己把 PR merge 掉 | **目前只靠 prompt 禁止，屬於 Soft 限制**：排程任務開出的 PR，作者顯示為使用者本人，GitHub ruleset 無法對「作者本人」要求另外的 approve，要做到 Hard 限制需要改用獨立的 machine user 身份開 PR |

### Hard / Soft 對照

為了不高估目前的防護程度，把每條規定明確標出是平台層級擋下的（Hard），還是目前只靠 prompt 約束的（Soft）：

| 規定 | 強度 |
| --- | --- |
| 不能直接改 `main` | Hard（GitHub Branch Ruleset） |
| 不能碰帳號下其他 repo | Hard（App 授權範圍 + git proxy） |
| WebFetch 只能打官方網域 | Hard（repo 的 `.claude/settings.json` allow rule） |
| 不能自己 merge PR | Soft（prompt 禁止，非平台強制） |
| 只能改報告檔 | Soft（prompt 限制），另有查核任務比對 diff + 人工 review 兩道事後檢查 |

**Hard Action**：

1. GitHub App 僅安裝在單一指定 repo，Agent 物理上碰不到帳號下的其他 repo；GitHub 憑證不落地在雲端 VM 上。
2. `main` 的分支保護規則在 GitHub 平台層級強制要求 PR，Agent 無法繞過；「人工在 PR 上看報告與查核結果、review 後 merge」是讓內容真正生效的唯一動作。
3. 「Agent 不會自己 merge」目前仍是已知的安全缺口（Soft），不是平台層級擋住的，後續要補強需改用獨立的 machine user 身份開 PR。

## 解決方案 Solution

### 1. 定時觸發：兩個獨立的 Claude Scheduler 排程

V2 不是一個 session 做完蒐集又做查核，而是兩個獨立排程、各自在各自的 session 裡執行：

- 蒐集任務：每天 07:00（Asia/Taipei）
- 查核任務：每天 08:00（Asia/Taipei），等蒐集任務開出 PR 後再讀取查核

### 2. GitHub 連接：Claude GitHub App，僅授權單一 repo

claude.ai 透過官方 GitHub App 連接 GitHub 帳號：

1. Plugins → 搜尋 GitHub → Add GitHub 帳號
2. 選擇官方 Claude GitHub App
3. Repository access 選 **Only select repositories**，只勾選本專案這一個 repo
4. Install，由 GitHub 完成 App 安裝與授權，claude.ai 顯示連接成功

刻意不授權「All repositories」，避免過度授權。憑證存在 Anthropic 伺服器端，session 透過 git proxy 存取 GitHub，雲端 VM 本身看不到 token。

### 3. GitHub 分支規則：`main` 需要 PR 才能合併

Repo → Settings → Rules → Rulesets → New branch ruleset：

| 設定項目 | 值 |
| --- | --- |
| Target | `main` |
| Require a pull request before merging | 勾選（Required approvals 設 0，個人專案由自己 review） |
| Block force pushes | 勾選 |
| Restrict deletions | 勾選 |
| Enforcement | Active |
| Bypass list | 留空 |

### 4. 蒐集任務（07:00）：直接開分支、開 PR

雲端 session 蒐集完成後：

1. 建立當日分支 `report/YYYYMMDD`
2. 寫入 `reports/YYYYMMDD/model-intel.md`
3. commit，推上該分支
4. 對 `main` 開一個 PR

同一天重跑時，依分支與 PR 的狀態處理，不會憑空多開分支：

| 狀態 | 條件 | 處理 |
| --- | --- | --- |
| A | 遠端沒有 `report/YYYYMMDD` | 從 `main` 開新分支、開新 PR |
| B | 分支存在，且有 open PR | 在同一個分支追加 commit，沿用原 PR，並留言說明舊的查核已過期 |
| C | 分支存在，但 PR 已 merge 或已關閉 | 先合併 `origin/main`，再追加 commit、開新 PR |

### 5. 查核任務（08:00，獨立 session）：回源查核、留 PR comment

查核任務不信任蒐集任務寫下的內容，而是讀取分支上的報告後，逐條回到報告附的來源連結重新查核，把查核結果留在對應 PR 底下當 comment，供人工 review 時參考。

### 6. 上 GitHub：人工看報告 + 查核結果，review 後 merge

因為 `main` 的 Ruleset 擋下任何非 PR 的變更，Agent 無法直接推進 `main`。人工在 PR 上看報告內容與查核任務留下的 comment，確認無誤後手動 merge；內容有問題就直接 close。

### 已知的執行限制

- GitHub 操作走 `gh api`（REST），`gh pr ...` 等依賴 GraphQL 的子指令目前不可用
- repo 是 shallow clone，`fetch` 需加 `--depth=50`，`push` 需用 `git -c push.negotiate=true push`
- WebFetch 需要已核准的網域、或網址本身來自使用者輸入或搜尋結果；排程執行時沒有人即時核准，未涵蓋到的網址會逾時失敗，因此 repo 的 `.claude/settings.json` 維護一份官方來源的 WebFetch allow rule，降低逾時機率

## Prompt

| 檔案 | 任務 | 觸發方式 |
| --- | --- | --- |
| [daily-model-intel.md](docs/v2/daily-model-intel.md) | 蒐集模型情報，寫入 `reports/YYYYMMDD/model-intel.md`，開分支與 PR | Anthropic Claude Scheduler（每日 07:00 自動） |
| [daily-model-review.md](docs/v2/daily-model-review.md) | 獨立回源查核該 PR 的報告內容，在 PR 留查核 comment | Anthropic Claude Scheduler（每日 08:00 自動） |

兩份 prompt 都要求排程任務建立在「已加入本 repo（具 push 權限）」的對話中，且開頭都有「執行前檢查」：工具不可用或 repo 狀態不符預期時，Agent 會先停下來回報，不會硬著頭皮繼續。

> repo 中的 prompt 為版控副本，修改時請同步更新排程任務中的 prompt。

V1 的兩份 prompt（[daily-model-intel.md](docs/v1/daily-model-intel.md)、[daily-model-pull.md](docs/v1/daily-model-pull.md)）僅作歷史參考，V2 不再使用 Claude Docs 中轉與本機手動同步這兩個步驟。

## 蒐集範圍

| 類別 | 內容 |
| --- | --- |
| 閉源模型與 API | 新模型、版本更新、價格、context window、rate limit、deprecation |
| Open-weight 模型 | 新權重釋出（參數量、授權、context 長度） |
| 自架推論生態 | vLLM、SGLang、llama.cpp、Ollama、TensorRT-LLM、量化版本（AWQ / GPTQ / FP8） |
| Benchmark | LMArena、SWE-bench、Artificial Analysis 等排行榜變動 |
| 雲端平台 | AWS Bedrock、Azure AI Foundry、Vertex AI 上架 / 下架 |

收錄規則與 V1 相同：

- 只收錄有明確日期、且在時間範圍內的項目
- 優先採用官方來源（官方 blog、release notes、GitHub releases、Hugging Face model card）
- 忽略傳聞；重大傳聞會標註「未證實」
- 某區塊沒有新消息就寫「無重大更新」，不硬湊

## 報告格式

報告本身的結構與 V1 相同，仍為固定結構的 Markdown：

```markdown
# 每日模型情報 — YYYY-MM-DD
> 涵蓋範圍：YYYY-MM-DD ~ YYYY-MM-DD

## TL;DR
## 閉源模型與 API
## 開源 / Open-weight
## 自架推論生態
## Benchmark 與排行榜
## 雲端平台上架
## 對我的影響（自架 vLLM / 企業部署觀點）
```

結尾附機器可讀的 JSON：

```json
{
  "date": "YYYY-MM-DD",
  "range": { "from": "YYYY-MM-DD", "to": "YYYY-MM-DD" },
  "items": [
    {
      "category": "closed | open | inference | benchmark | cloud",
      "vendor": "",
      "title": "",
      "url": "",
      "importance": "high | medium | low"
    }
  ]
}
```

與 V1 不同：**不再維護 `manifest.json` 與版本號（`vN`）**。版本歷史改由 git 的 commit 與 PR 紀錄作為唯一來源，每日只有一份 `reports/YYYYMMDD/model-intel.md`；同一天重跑蒐集任務時，直接覆寫這份檔案並在同一分支追加 commit，不另外產生 `_v2`、`_v3` 之類的檔案。

## Repo 結構

```
2026-AI-Model-Daily-Collector/
├── README.md                         # 本文件：V2 說明
├── docs/
│   ├── v1/                           # V1 封存
│   │   ├── README.md                 # V1 README
│   │   ├── architecture-v1.png
│   │   ├── architecture-v1.svg
│   │   ├── daily-model-intel.md      # V1 蒐集任務 prompt（僅歷史參考）
│   │   └── daily-model-pull.md       # V1 同步任務 prompt（僅歷史參考）
│   └── v2/
│       ├── architecture-v2.png       # 架構圖（本文件使用）
│       ├── architecture-v2.svg       # 架構圖原始檔
│       ├── daily-model-intel.md      # 蒐集任務 prompt（排程 07:00）
│       └── daily-model-review.md     # 查核任務 prompt（排程 08:00）
└── reports/
    ├── 20261120/ ~ 20261123/         # V1 時期，含 manifest.json 與 vN 版本檔
    └── 20261125/ 之後                 # V2 時期，每日只有 model-intel.md，無 manifest.json
```

## 前置需求

- 可使用 Claude Code（claude.ai/code）與 Anthropic Claude Scheduler 的 Claude 付費方案
- GitHub 帳號已安裝官方 Claude GitHub App，且安裝範圍限定本專案這一個 repo
- Repo 的 `main` 分支已設定 Branch Ruleset（Require PR、Block force pushes、Restrict deletions）
- 蒐集任務、查核任務這兩個排程，都要建立在「已經加入這個 repo」的對話裡，否則執行時沒有 push 權限
- 不再需要本機電腦：V1 的同步任務需要 Claude 桌面版連線本機資料夾，V2 全部在雲端完成

## License

本專案採用 CC BY 4.0（姓名標示 4.0 國際）授權。

你可以自由分享、修改，也可以商業使用本專案內容，但須標註出處（作者與本 repo 連結），並說明是否有修改。

- 授權範圍僅限本專案自行撰寫的內容（prompt、文件、報告文字）。
- 報告中引用或摘要的第三方內容，著作權仍屬原作者，請依原始來源的條款使用。

## 免責聲明

- 本專案的每日報告由 AI Agent 自動產生，可能含有錯誤、遺漏或過時資訊，僅供參考，請以原始來源為準。
- 本專案內容按「現狀」提供，不提供任何明示或默示的保證。因使用本專案內容而產生的任何損失或後果，作者不負任何責任。
- 報告內容不構成技術選型、採購或投資建議。
