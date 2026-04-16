# Git 版本控制

> 相關筆記：[[Github Actions]] | [[Jenkins]] | [[Software Engineering]]

---

## 一句話理解 Git

> Git 是一個**分散式版本控制系統**，記錄程式碼的每一次變更，讓你可以在任何時間點「回到過去」，也讓多人協作不互相覆蓋。

---

## Git 的三個區域

> 理解這三個區域，是理解所有 Git 指令的基礎！

```
工作目錄              暫存區              本地儲存庫           遠端儲存庫
Working Directory  Staging Area        Local Repo          Remote Repo
      │                 │                   │                   │
      │  git add ──────▶│                   │                   │
      │                 │  git commit ──────▶│                   │
      │                 │                   │  git push ────────▶│
      │◀─ git checkout ─│◀─────────────────────────────────────  │
      │                 │                   │◀── git fetch ──────│
      │◀───────────────────── git pull ──────────────────────────│
```

---

## 核心指令詳解

### clone / init

```bash
# 從遠端複製整個儲存庫（包含所有歷史）
git clone https://github.com/user/repo.git
git clone https://github.com/user/repo.git my-folder  # 指定資料夾名稱

# 在現有目錄初始化 Git
git init
```

### add（加入暫存區）

```bash
git add file.txt          # 加入指定檔案
git add src/              # 加入整個資料夾
git add .                 # 加入所有變更（謹慎使用！）
git add -p                # 互動式選擇要加入的區塊（patch mode）

git status                # 查看哪些檔案在暫存區 / 工作區
git diff                  # 查看工作區 vs 暫存區的差異
git diff --staged         # 查看暫存區 vs 上次 commit 的差異
```

### commit（提交到本地儲存庫）

```bash
git commit -m "feat: 新增用戶登入功能"
git commit                # 開啟編輯器寫詳細訊息
git commit --amend        # 修改最後一次 commit（未 push 才能用！）

# Commit Message 好習慣（Conventional Commits）
# <type>: <description>
# feat:     新功能
# fix:      修 bug
# docs:     文件
# refactor: 重構（不影響功能）
# test:     測試
# chore:    雜務（設定、工具）
```

### push / pull / fetch

```bash
# push：把本地 commit 推到遠端
git push                          # 推到預設遠端 (origin)
git push origin main              # 明確指定 remote 和 branch
git push -u origin feature/login  # -u 設定追蹤關係（之後只需 git push）
git push --force-with-lease       # 強制推（比 --force 安全，會先確認）

# fetch：把遠端的變更抓下來，但不合併
git fetch origin           # 更新遠端追蹤分支，不動你的工作區

# pull：fetch + merge（或 fetch + rebase）
git pull                   # = git fetch + git merge
git pull --rebase          # = git fetch + git rebase（歷史更乾淨）
```

**fetch vs pull：**
```
fetch：看一下遠端有什麼新的，但先不要動我的程式碼
pull：直接把遠端的變更合進來
```

> 實務建議：先 `git fetch` 確認遠端狀況，再決定要 `merge` 還是 `rebase`。

---

## Branch 分支操作

```bash
# 查看分支
git branch        # 本地分支
git branch -r     # 遠端分支
git branch -a     # 全部

# 建立分支
git branch feature/user-auth        # 建立
git checkout feature/user-auth      # 切換
git checkout -b feature/user-auth   # 建立並切換（常用）
git switch -c feature/user-auth     # 新語法（同上）

# 刪除分支
git branch -d feature/user-auth     # 刪除（已合併）
git branch -D feature/user-auth     # 強制刪除（未合併也刪）
git push origin --delete feature/user-auth  # 刪除遠端分支
```

---

## Branch 策略：Feature Branch + PR 流程

```
main（正式環境）
  └── develop（整合測試）
        ├── feature/login（功能開發）
        ├── feature/payment（功能開發）
        └── fix/login-bug（修 bug）
```

**標準 PR 工作流程：**
```
1. git checkout -b feature/my-feature   # 從 main/develop 開新分支
2. 開發功能，多次 commit
3. git push -u origin feature/my-feature
4. 在 GitHub/GitLab 開 Pull Request（PR）/ Merge Request（MR）
5. Code Review 同事審查
6. 通過後 Merge 進 develop / main
7. 刪除 feature 分支
```

**為什麼要用 Feature Branch：**
- 主分支永遠保持可發布狀態
- 每個功能獨立開發，互不干擾
- PR 提供 Code Review 機制
- 可以同時進行多個功能開發

---

## merge vs rebase

> 這是最常被問的問題！兩者都是「整合分支」，但歷史記錄不同。

### merge（合併）

```bash
git checkout main
git merge feature/login
```

```
feature: A - B - C
                  \
main:    D - E --- F（Merge Commit）

特點：
✅ 保留完整歷史，每個 commit 的時間線真實
✅ 安全，不改寫歷史
❌ 歷史圖複雜（很多 merge commit）
```

### rebase（變基）

```bash
git checkout feature/login
git rebase main
```

```
Before:
main:    D - E
feature: D - A - B - C

After rebase:
main:    D - E
feature: D - E - A' - B' - C'（接在 E 後面，commit 被重寫）

特點：
✅ 歷史線性，乾淨易讀
✅ 適合讓 feature branch 跟上 main 的最新進度
❌ 改寫了 commit hash（已推到遠端的分支不可 rebase！）
```

### 使用時機

| 情境 | 建議指令 |
|------|--------|
| 把 feature 合入 main（正式合併） | `merge`（保留分支歷史） |
| 更新 feature 分支（跟上 main 進度） | `rebase`（保持線性歷史） |
| 已推到遠端的分支 | 絕對不要 `rebase`！ |

> **黃金法則：** Public（已推送）的 commit 不能 rebase！會讓其他人的歷史對不上。

---

## 解決 Conflict（衝突）

**衝突發生的情況：** 兩個人修改了同一個檔案的同一行。

```bash
# 步驟 1：執行 merge 或 rebase 時發生衝突
git merge feature/login
# CONFLICT (content): Merge conflict in src/auth.js

# 步驟 2：打開衝突檔案
```

```
<<<<<<< HEAD（你目前的分支）
const login = () => { return "old version"; }
=======（分隔線）
const login = () => { return "new version"; }
>>>>>>> feature/login（要合併進來的分支）
```

```bash
# 步驟 3：手動編輯，保留正確的程式碼，刪掉標記
const login = () => { return "new version"; } # 決定保留這個

# 步驟 4：標記已解決
git add src/auth.js

# 步驟 5：繼續 merge 或 rebase
git merge --continue   # merge 繼續
git rebase --continue  # rebase 繼續

# 如果要放棄
git merge --abort
git rebase --abort
```

---

## git stash（暫存工作）

> 白話：把目前還沒做完的修改「暫時收起來」，讓工作區乾淨，之後再拿回來。

```bash
# 使用情境：正在開發 feature，突然要切去修緊急 bug
git stash             # 收起所有修改（包含 tracked 檔案）
git stash push -m "WIP: 登入功能" # 加上說明

git stash list        # 查看所有 stash
# stash@{0}: WIP: 登入功能
# stash@{1}: On main: 修改設定

git stash pop         # 拿回最新的 stash（並刪除它）
git stash apply stash@{1}  # 拿回指定的 stash（不刪除）
git stash drop stash@{0}   # 刪除指定的 stash
git stash clear       # 清空所有 stash
```

---

## git cherry-pick（挑選 commit）

> 白話：把某個 commit 的變更「複製」到當前分支，不用整個分支合併。

```bash
# 使用情境：某個 commit 只想要 hotfix，不想合並整個分支
git log --oneline feature/payment
# abc1234 修正金額計算錯誤（只想要這個！）
# def5678 新增支付頁面
# ghi9012 修改 UI

git cherry-pick abc1234  # 把那個 commit 複製過來

# 挑選多個
git cherry-pick abc1234 def5678
git cherry-pick abc1234..ghi9012  # 範圍
```

---

## git reset（重置）

> 讓當前分支退回到某個 commit。**三種模式很重要！**

```bash
# 格式
git reset <mode> <commit>
```

| 模式 | 暫存區 | 工作區 | 使用情境 |
|------|--------|--------|--------|
| `--soft` | 保留變更 | 保留變更 | 想重新 commit |
| `--mixed`（預設） | 清空暫存 | 保留變更 | 想重新整理再 commit |
| `--hard` | 清空 | 清空（**消失！**） | 確定要丟棄所有變更 |

```bash
# --soft：退回 commit，但變更保留在暫存區
git reset --soft HEAD~1    # 退回一個 commit
# 常用：commit 訊息寫錯，想重寫

# --mixed（預設）：退回 commit，變更保留在工作區（未 staged）
git reset HEAD~1
git reset HEAD~2           # 退回兩個 commit

# --hard：徹底丟棄（謹慎！）
git reset --hard HEAD~1
git reset --hard origin/main  # 強制跟遠端一樣（會丟失本地修改！）
```

> **`HEAD~1` 是什麼？**
> `HEAD` 指向當前 commit，`~1` 是往前一個，`~3` 是往前三個。

---

## 其他實用指令

```bash
# git log：查看歷史
git log --oneline --graph --all  # 圖形化顯示所有分支
git log -p                       # 顯示每次 commit 的 diff

# git diff：查看差異
git diff HEAD~1 HEAD             # 最後兩個 commit 的差異
git diff main..feature/login     # 兩個分支的差異

# git blame：查看每行程式碼是誰寫的
git blame src/auth.js

# git reflog：查看所有操作記錄（救援神器！）
git reflog  # 即使 reset --hard 也能找回

# git tag：標記版本
git tag v1.0.0
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

---

## .gitignore

```gitignore
# 不要追蹤的檔案類型

# 依賴套件（通常很大）
node_modules/
vendor/

# 環境設定（含密碼！絕對不能上傳）
.env
.env.local
*.env

# 編譯產物
dist/
build/
__pycache__/
*.pyc
*.class

# IDE 設定
.idea/
.vscode/
*.swp

# 作業系統檔案
.DS_Store
Thumbs.db
```

---

## 常見工作流程比較

| 工作流程 | 說明 | 適合 |
|---------|------|------|
| **GitHub Flow** | main + feature branch，合併即部署 | 小團隊、持續部署 |
| **Git Flow** | main + develop + feature/release/hotfix | 版本發佈明確的專案 |
| **Trunk-based** | 直接推 main，用 Feature Flag | 大型團隊、快速迭代 |

**GitHub Flow（最常見）：**
```
main
 ├── feature/A → PR → merge → 刪除
 ├── feature/B → PR → merge → 刪除
 └── hotfix/C  → PR → merge → 刪除
```

---

## 與 CI/CD 的關係

> Git 是 CI/CD 的觸發器，見 [[Github Actions]] 和 [[Jenkins]]

```
git push → 觸發 CI pipeline
               ↓
           自動測試
               ↓
           自動建構（Build）
               ↓
           自動部署（CD）
```

---

## 面試快速複習

- [ ] 說明 Working Directory、Staging Area、Local Repo 的關係
- [ ] `fetch` 和 `pull` 的差異
- [ ] `merge` 和 `rebase` 各適合什麼情境？黃金法則是什麼？
- [ ] `git reset --soft` vs `--mixed` vs `--hard` 的差異
- [ ] 解決衝突的完整步驟
- [ ] `cherry-pick` 的使用情境
- [ ] `stash` 什麼時候用？
