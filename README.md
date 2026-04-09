# PlanFirst

一個 Claude Code Skill，強制執行「先規劃、再動手」的專案開發流程。

收到專案需求後，PlanFirst 會先建立完整計畫並取得使用者確認，才開始任何實作。

---

## 運作方式

PlanFirst 分四個階段執行：

**Phase 0 — 評估需求清晰度**
確認專案目標、功能模組、技術邊界是否明確。若有缺口，最多問 2 個關鍵問題。

**Phase 1 — 建立計畫草稿**
產出 Mermaid 任務樹與 TODO List，標記 Checkpoint 位置，等待使用者確認後才繼續。

**Phase 2 — 建立 6 個核心文件**
- `docs/decisions.md` — 所有技術與架構決策的記錄容器
- `docs/architecture.md` — 系統總覽、模組說明、技術選型（含為什麼）
- `docs/security-rules.md` — 可重用的安全規範 Checklist
- `docs/naming-conventions.md` — 檔案與資料夾命名規則
- `docs/error-handling.md` — 錯誤分類、API 回傳格式、Logging、Retry 策略
- `AGENTS.md` — Claude agent 的專案快速上手指南

**Phase 3 — 帶 Checkpoint 執行任務**
依序執行 TODO List。每遇到 `[🔁] Checkpoint`，暫停審查命名規範、錯誤處理，以及該 Checkpoint 指定的文件（安全或架構），通過後才繼續。

---

## 檔案說明

| 檔案 | 說明 |
|---|---|
| `SKILL.md` | 完整工作流程規格，包含四個 Phase、Feedback Loop、decisions.md 寫入規則 |
| `document-structures.md` | 6 個核心文件的詳細結構規範 |

---

## 使用方式

對 Claude 說：
> 「幫我規劃專案」／「plan this project」／`/planfirst`
