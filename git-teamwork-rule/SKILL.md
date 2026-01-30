---
name: git-teamwork-rule
description: 團隊 Git 協作規範 - 統一 push/pull 流程，避免版本衝突，適用於多人共同開發專案
triggers:
  - git push
  - git pull
  - push code
  - pull code
  - 上傳程式碼
  - 下載程式碼
  - 推送
  - 拉取
  - commit
  - 提交程式碼
  - sync code
  - 同步程式碼
---

# Git 團隊協作規範

## 適用場景
- 多人同時開發同一專案
- 需要統一版本控制流程
- 避免 merge conflicts 和版本錯亂

---

## 🔐 Branch 策略

```
main (受保護，僅透過 PR 合併)
  │
  ├── feature/功能名稱     ← 新功能開發
  ├── fix/修復描述         ← Bug 修復
  ├── refactor/重構描述    ← 程式重構
  └── docs/文件描述        ← 文件更新
```

### Branch 命名規範
| 類型 | 格式 | 範例 |
|------|------|------|
| 新功能 | `feature/簡短描述` | `feature/user-login` |
| 修復 | `fix/issue描述` | `fix/api-timeout` |
| 重構 | `refactor/模組名` | `refactor/auth-module` |
| 文件 | `docs/主題` | `docs/api-readme` |

---

## 📋 標準工作流程

### 1. 開始工作前（每日必做）

```bash
# 確保在 main branch
git checkout main

# 拉取最新程式碼
git pull origin main

# 建立新的 feature branch
git checkout -b feature/你的功能名稱
```

### 2. 開發過程中

```bash
# 小而頻繁的 commit（每完成一個小功能就 commit）
git add .
git commit -m "類型: 簡短描述"

# 每隔幾小時更新一次 main 的變更（避免累積衝突）
git fetch origin
git merge origin/main
```

### 3. 準備提交

```bash
# 推送你的 branch
git push origin feature/你的功能名稱

# 到 GitHub 發起 Pull Request
# PR Title 格式: [類型] 功能描述
# 例如: [Feature] 新增用戶登入功能
```

### 4. PR 合併後

```bash
# 切回 main
git checkout main

# 拉取最新程式碼
git pull origin main

# 刪除本地已合併的 branch
git branch -d feature/你的功能名稱
```

---

## 📝 Commit Message 規範

### 格式
```
類型: 簡短描述 (不超過 50 字)

[可選] 詳細說明
```

### 類型列表
| 類型 | 用途 | 範例 |
|------|------|------|
| `feat` | 新功能 | `feat: 新增 Google 登入` |
| `fix` | Bug 修復 | `fix: 修正 API timeout 問題` |
| `refactor` | 重構（不改變功能） | `refactor: 優化資料庫查詢邏輯` |
| `style` | 格式調整（不影響程式邏輯） | `style: 調整程式碼縮排` |
| `docs` | 文件更新 | `docs: 更新 API 文件` |
| `test` | 測試相關 | `test: 新增單元測試` |
| `chore` | 雜項（建置、依賴等） | `chore: 更新 npm packages` |

---

## ⚠️ 衝突處理

### 當發生 merge conflict 時

```bash
# 1. 先拉最新的 main
git fetch origin
git merge origin/main

# 2. 衝突檔案會標記如下：
<<<<<<< HEAD
你的修改
=======
別人的修改
>>>>>>> origin/main

# 3. 手動編輯解決衝突後
git add .
git commit -m "resolve: merge conflict with main"
git push
```

### 預防衝突的最佳實踐
1. **分工明確** - 不同人負責不同模組
2. **頻繁同步** - 每天至少 pull 一次 main
3. **小 PR** - 每個 PR 不超過 300 行更動
4. **溝通** - 要動共用檔案前先告知團隊

---

## 🛡️ 保護 main branch（首次設定）

在 GitHub repo 執行一次：

```bash
# 1. 開啟 Branch Protection
gh api repos/{owner}/{repo}/branches/main/protection \
  -X PUT \
  -f required_status_checks='{"strict":true,"contexts":[]}' \
  -f enforce_admins=false \
  -f required_pull_request_reviews='{"required_approving_review_count":0}' \
  -f restrictions=null
```

或手動設定：
1. GitHub → Settings → Branches → Add rule
2. Branch name pattern: `main`
3. ✅ Require a pull request before merging

---

## 👥 新增協作者

```bash
# 使用 GitHub CLI 邀請協作者
gh repo add-collaborator {owner}/{repo} {github-username} --permission push
```

---

## 🔧 常用 Git 別名（可選設定）

```bash
# 設定常用別名
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.st status
git config --global alias.cm 'commit -m'
git config --global alias.pullm 'pull origin main'
git config --global alias.sync '!git fetch origin && git merge origin/main'
```

設定後可用：
- `git co main` = `git checkout main`
- `git pullm` = `git pull origin main`
- `git sync` = 同步 main 最新變更

---

## 📊 快速參考卡

```
┌─────────────────────────────────────────────────────────────┐
│                    每日工作流程                               │
├─────────────────────────────────────────────────────────────┤
│ 1. git checkout main && git pull origin main                │
│ 2. git checkout -b feature/xxx                              │
│ 3. 開發... git add . && git commit -m "feat: xxx"           │
│ 4. git push origin feature/xxx                              │
│ 5. GitHub 發 PR → Review → Merge                            │
│ 6. git checkout main && git pull && git branch -d feature/x │
└─────────────────────────────────────────────────────────────┘
```

---

## ❓ FAQ

**Q: 可以直接 push 到 main 嗎？**
A: 不行！所有變更必須透過 PR 合併。

**Q: 開了很久的 branch，怎麼同步 main？**
A: 定期執行 `git fetch origin && git merge origin/main`

**Q: 不小心 commit 到 main 了怎麼辦？**
A: 
```bash
git reset --soft HEAD~1  # 撤回 commit（保留修改）
git checkout -b feature/xxx  # 建立新 branch
git checkout main
git reset --hard origin/main  # 還原 main
```
