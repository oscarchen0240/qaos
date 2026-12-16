# qa-agent-os 協作規則

## Worktree 隔離規則
- 一個 session 一個 worktree。開工前先確認 `pwd` 與 `git branch --show-current`；若在 main 的主目錄（`~/Desktop/qa-agent-os`），先 `git worktree add ../qa-agent-os-<任務名> -b <分支>` 再開工
- 只在自己的 worktree 路徑下讀寫檔案，一律使用該 worktree 的絕對路徑；不得寫入主目錄或其他 worktree
- 交辦給其他 session 的 prompt 必須寫明對方的 worktree 絕對路徑與分支
- commit 前跑 `git status`，只 `git add` 本 session 改過的檔案，禁止 `git add -A`／`git add .`
- 發現不是自己改的未 commit 變更：停下來回報，不修改、不 commit、不 stash
- 跑完整測試時用 `git archive HEAD` 匯出乾淨目錄，或確認工作區乾淨後再跑
- Codex 複審只針對已 commit 的 SHA，不審工作區
- 例外：主目錄的 `review-handoff/`（未進版控）是 Claude／Codex 交接區，可讀寫，但每個任務只寫自己的子目錄
- 任務完成並 merge 回 main 後，用 `git worktree remove` 收掉該 worktree

## Merge 前必經 Codex code review
- 程式變更 merge 回 main 前，必須以 `codex exec` 送 Codex code review，審查對象為已 commit 的 SHA，結果寫入 `review-handoff/<任務子目錄>/`
- Codex 提出的問題須全部修正並再送複審，直到問題清零才可 merge；Oscar 明確決定延後的項目需記錄在交接區，不算未清零
- 未經 Oscar 確認，不得自行 merge 回 main

## 只推 GitHub
- 唯一的遠端是 GitHub（remote `github`，https://github.com/oscarchen0240/qaos）；2026-12-16 起不再 push、開 MR 或 merge 到 GitLab（remote `origin`，只留作歷史，不再同步）
- 程式變更：功能分支 push 到 `github`，以 `gh pr create -R oscarchen0240/qaos` 開 PR，說明只寫最終結果
- CI 在 GitHub Actions 執行；merge 前確認 PR 的 CI 綠燈
- merge 前先 `git fetch github`，確認 `github/main` 是分支的祖先；main 已前進時，先 rebase 或合併最新 main、重跑測試，再請 Oscar 確認，fetch 與 merge 不可寫在同一個指令裡
- 經 Oscar 確認後以 `gh pr merge` merge，之後確認 main 的 CI 結果，並把本機 main 同步到 `github/main`
- 避開 21:00～21:30（每晚資料 push 排程）；QAOS 資料 commit 直接在本機 main，由排程推到 GitHub，不開 PR
- 交辦給其他 session 的 prompt 必須寫明「只推 GitHub、開 GitHub PR，不要推 GitLab」

## 注意事項
- 本專案避免用 Codex Desktop 匯入 Claude 對話；若有匯入，事後檢查 `git status` 與 `.codex/`、`AGENTS.md` 是否被重新產生或覆寫
