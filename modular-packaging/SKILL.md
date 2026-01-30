---
name: modular-packaging
description: 將專案功能模組化封裝成獨立子項目，可透過 GitHub 分享給他人使用
---

# 模組化封裝指南

將專案中的功能模組封裝成獨立的開源子項目，方便透過 GitHub 分享。

## 封裝步驟

### 1. 建立獨立目錄結構

```
packages/
└── {module-name}/
    ├── README.md           # 完整說明文檔
    ├── LICENSE             # MIT 授權
    ├── package.json        # NPM 設定
    ├── .env.example        # 環境變數範例（無敏感值）
    ├── .gitignore
    ├── tsconfig.json
    ├── src/
    │   ├── index.ts        # 主程式入口
    │   ├── handlers/       # 處理邏輯
    │   ├── services/       # 服務層
    │   ├── types/          # TypeScript 型別
    │   └── utils/          # 工具函數
    ├── public/             # 前端頁面（如有）
    └── docs/               # 詳細文檔（如需要）
```

### 2. README.md 結構

```markdown
# {模組名稱}

{簡短描述}

## ✨ 功能特色

- 功能 1
- 功能 2
- ...

## 📸 功能截圖（如有）

## 🚀 快速開始

### 環境需求
- Node.js >= 18
- 其他依賴...

### 安裝步驟
1. Clone 專案
2. 安裝依賴
3. 設定環境變數
4. 啟動服務

### 環境變數設定
說明每個環境變數的用途

## 📖 使用說明

### 功能 A
詳細操作步驟

### 功能 B
詳細操作步驟

## 🔧 API 端點（如有）

| 端點 | 方法 | 說明 |
|------|------|------|

## 📦 部署

### Cloud Run 部署
### Docker 部署

## 🤝 貢獻指南

## 📄 授權

MIT License

## 👤 作者

{作者資訊}
```

### 3. LICENSE 檔案內容

使用以下 MIT 授權模板：

```
MIT License

Copyright (c) {年份} {作者名}

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### 4. 敏感資訊清理檢查表

封裝前必須移除或替換以下內容：

- [ ] API Keys（替換為 `YOUR_API_KEY`）
- [ ] Database URLs（替換為範例格式）
- [ ] 帳號密碼（移除）
- [ ] 內部 URLs（替換為 `https://your-domain.com`）
- [ ] 公司特定資訊（通用化）
- [ ] 個人 Email（替換為範例）
- [ ] 專案特定 ID（替換為說明）

### 5. .env.example 範例

```bash
# === 必要設定 ===
LINE_CHANNEL_ACCESS_TOKEN=your_line_channel_access_token
LINE_CHANNEL_SECRET=your_line_channel_secret
GEMINI_API_KEY=your_gemini_api_key

# === 可選設定 ===
PORT=3000
NODE_ENV=development
```

### 6. package.json 範例

```json
{
  "name": "@vibecoiding/{module-name}",
  "version": "1.0.0",
  "description": "{描述}",
  "main": "dist/index.js",
  "scripts": {
    "dev": "ts-node-dev src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js"
  },
  "keywords": ["line-bot", "gemini", "ai"],
  "author": "Amos Huang <service@amoshuang.cc>",
  "license": "MIT",
  "homepage": "https://vibecoding.amoshuang.cc",
  "repository": {
    "type": "git",
    "url": "https://github.com/amoswish-hua/{repo-name}"
  }
}
```

### 7. 程式碼通用化

1. **硬編碼字串**：改為環境變數或設定檔
2. **公司特定邏輯**：抽取為可設定的參數
3. **API 路徑**：使用相對路徑或可設定的 base URL
4. **資料表結構**：提供範例 schema 和說明

## 預設作者資訊

```
MIT by Amos Huang
service@amoshuang.cc
https://vibecoding.amoshuang.cc
```

## 執行封裝

1. 確認要封裝的模組範圍
2. 建立 `packages/{module-name}` 目錄
3. 複製相關程式碼
4. 執行敏感資訊清理
5. 撰寫完整 README
6. 建立 LICENSE
7. 測試獨立運行
8. Push 到獨立 GitHub Repo
