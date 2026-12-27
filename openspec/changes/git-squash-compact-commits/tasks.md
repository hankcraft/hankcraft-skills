## 1. 修改共用技能指引

- [ ] 1.1 調整 `plugins/hankcraft-skills/skills/git-squash/SKILL.md` 的範圍判定與分組規則。用匯出標題案例走讀，確認既有三筆提交能合成一筆，插入獨立修正時仍能把分散的功能變更歸在一起，已精簡的分支則保留原提交。
- [ ] 1.2 改寫 OpenSpec 範例並同步根目錄 `README.md` 摘要。用任務 6.1 至 6.4 核對規劃與實作各一筆，再以兩個獨立功能核對跨功能驗收的勾選時機。確認繼承狀態與未完成任務不變，缺少佐證會停止替換。

## 2. 驗證分組與歷史保護

- [ ] 2.1 在拋棄式本機 Git 儲存庫依更新後的技能重播上述案例。用 `git log --reverse -p` 檢查每筆內容、修正根因及勾選時機，比對新舊樹識別碼與備份指向。回退工作樹功能後，查重回歸測試仍須通過。對精簡結果再執行一次，確認提交識別碼不變。
- [ ] 2.2 在同一隔離環境驗證全部抵銷時不產生空提交。分別模擬中間檢查失敗、最終樹不符及分支被並行更新，確認均未覆蓋現有分支、索引、工作檔或未追蹤檔案。
- [ ] 2.3 執行 `uvx --from skills-ref==0.1.0 agentskills validate plugins/hankcraft-skills/skills/git-squash`、`claude plugin validate .` 與 `openspec validate git-squash-compact-commits --strict`。依 `.github/workflows/validate.yml` 確認兩套外掛的 JSON 清單皆可解析，記錄驗證結果。
