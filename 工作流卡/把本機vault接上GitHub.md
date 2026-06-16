---
類型: 工作流卡
名稱: 把本機vault接上GitHub
任務: [備份知識庫, 讓web版AI能讀到本機內容]
搭配工具: [gh (GitHub CLI), git, Homebrew]
版本: v1
最後更新: 2026-06-16
狀態: 實測可用
---

# 把本機vault接上GitHub

## 一句話
把本機的知識庫第一次推上 GitHub，搭一座橋——讓只能讀網址的 web 版 Claude 也能讀到本機 vault 的內容。

## 怎麼用（步驟）
1. 確認本機資料夾已是 git 倉庫、且已有 commit（`git status` 應顯示 on branch main、working tree clean）。
2. 裝 GitHub CLI：`brew install gh`（沒有 Homebrew 要先裝）。
3. 登入：在真 zsh 終端機（不是 Claude Code）打 `gh auth login`，選 GitHub.com → HTTPS → Yes → Login with a web browser → 複製 8 碼 → 開瀏覽器貼碼 → Authorize → 終端機出現「Logged in as 帳號」。
4. 建遠端倉庫並推上去：`gh repo create 倉庫名 --public --source=. --remote=origin --push`（要 web Claude 讀得到就選 public；private 則 web 讀不到）。
5. 驗證：開 `https://github.com/帳號/倉庫名` 看檔案在不在；要讓 web Claude 讀，網址格式是 `https://raw.githubusercontent.com/帳號/倉庫名/main/檔名`。
6. 日後更新：改完檔 → `git add` + `commit` → `git push` 即可，不用再 create。

## 失效邊界 / 踩過的坑
- 站錯資料夾坑：終端機提示字元顯示的資料夾名只是「現在站哪」的暱稱，同名資料夾可能存在多處（例如 Documents 和 Google Drive 各有一個）。執行會改東西的指令前，先用 `pwd` 確認絕對路徑。今天就因站在 Google Drive 的同名資料夾而報「not a git repository」。
- 認清在跟誰講話：登入這種要開瀏覽器、貼密碼的互動，要在真 zsh（% 提示字元）做，Claude Code（> 對話框）接不住。
- web Claude 的 fetch 限制：它只能讀「使用者親手貼進對話的網址」或「先前搜尋結果出現過的網址」，不能讀它自己生成的網址。所以要驗證 web 讀得到，得由你把 raw 網址貼給它。

## 來源
- 自己的實測，建這個知識庫接上 GitHub 的過程（2026-06-16）。
