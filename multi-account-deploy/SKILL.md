---
name: multi-account-deploy
description: 多帳號部署管理 - 自動切換 GitHub 和 GCP 帳號以部署到正確的環境
triggers:
  - deploy
  - push
  - cloud run
  - gcloud
  - git push
---

# 多帳號部署管理

此 Skill 協助管理不同專案使用不同的 GitHub 和 GCP 帳號進行部署。

## 專案配置檔

每個專案根目錄應有 `.deploy-config.json` 檔案：

```json
{
  "projectName": "專案名稱",
  "github": {
    "account": "amos-sic",
    "repo": "https://github.com/amos-sic/pm.git"
  },
  "gcp": {
    "account": "amos@sicglobal.net",
    "project": "gen-lang-client-0110127444",
    "region": "asia-east1",
    "service": "sic-pm-bot"
  }
}
```

## 部署前檢查流程

當使用者要求部署或 push 程式碼時，**必須**執行以下步驟：

### 1. 讀取專案配置

```bash
cat .deploy-config.json
```

### 2. 檢查並切換 GitHub 帳號

```bash
# 檢查當前 GitHub 帳號
gh auth status

# 如果當前帳號不是配置的帳號，執行切換
gh auth switch --user <配置的 github.account>
```

### 3. 檢查並切換 GCP 帳號

```bash
# 檢查當前 GCP 帳號
gcloud config get-value account
gcloud config get-value project

# 如果需要切換
gcloud config set account <配置的 gcp.account>
gcloud config set project <配置的 gcp.project>
```

### 4. 執行部署

確認帳號正確後，再執行部署命令。

## 快速切換命令

### GitHub 帳號列表
```bash
gh auth status
```

### GCP 帳號列表
```bash
gcloud auth list
gcloud config configurations list
```

### 完整切換腳本
```bash
# 切換到指定專案配置
PROJECT_CONFIG=$(cat .deploy-config.json)
GH_ACCOUNT=$(echo $PROJECT_CONFIG | jq -r '.github.account')
GCP_ACCOUNT=$(echo $PROJECT_CONFIG | jq -r '.gcp.account')
GCP_PROJECT=$(echo $PROJECT_CONFIG | jq -r '.gcp.project')

gh auth switch --user $GH_ACCOUNT
gcloud config set account $GCP_ACCOUNT
gcloud config set project $GCP_PROJECT
```

## 常見帳號配置

| 專案 | GitHub 帳號 | GCP 帳號 | GCP Project |
|------|-------------|----------|-------------|
| SIC PM Bot | amos-sic | amos@sicglobal.net | gen-lang-client-0110127444 |
| 個人專案 | amoswish-huang | (個人) | (個人 project) |

## 注意事項

1. **永遠在 push 前確認帳號**：錯誤的帳號會導致權限錯誤
2. **使用 `.deploy-config.json`**：讓 AI 自動識別正確的部署配置
3. **GitHub 和 GCP 需分別切換**：兩者使用不同的認證系統

---

## #專案部署配置 - 部署後確認

**每次成功部署後，必須確認並更新 `.deploy-config.json`：**

### 確認清單

1. **GitHub 配置是否正確？**
   - [ ] `github.account` 與實際 push 的帳號一致
   - [ ] `github.repo` 與 `git remote -v` 輸出一致

2. **GCP 配置是否正確？**
   - [ ] `gcp.account` 與 `gcloud config get-value account` 一致
   - [ ] `gcp.project` 與 `gcloud config get-value project` 一致
   - [ ] `gcp.service` 與 Cloud Run 服務名稱一致
   - [ ] `gcp.region` 與部署區域一致

3. **如有變更，更新 `.deploy-config.json` 並 commit**

### 自動確認指令

```bash
# 顯示當前配置與實際狀態對比
echo "=== 配置 vs 實際 ==="
echo "GitHub 配置: $(jq -r '.github.account' .deploy-config.json)"
echo "GitHub 實際: $(gh auth status 2>&1 | grep 'Logged in' | head -1)"
echo "GCP 配置: $(jq -r '.gcp.account' .deploy-config.json)"
echo "GCP 實際: $(gcloud config get-value account 2>/dev/null)"
echo "Project 配置: $(jq -r '.gcp.project' .deploy-config.json)"
echo "Project 實際: $(gcloud config get-value project 2>/dev/null)"
```
