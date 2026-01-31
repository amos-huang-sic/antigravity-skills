---
name: Ragic Integration & LINE LIFF Best Practices
description: 防止 Ragic API 整合和 LINE LIFF 開發中的常見錯誤。涵蓋欄位映射、陣列處理、類型安全和 LIFF 配置。
---

# Ragic 整合與 LINE LIFF 最佳實踐

本 SKILL 基於 2026-01-31 Domain Groups 功能開發中所犯的錯誤進行分析與總結。

---

## 🔴 錯誤分析 (Error Analysis)

### 錯誤 1: Ragic 欄位名稱映射錯誤

**問題描述:**
假設 Ragic API 返回數字 ID 作為欄位鍵（如 `1000001`），但實際返回的是中文欄位名稱（如 `分組`、`客戶名稱`）。

**錯誤代碼:**
```typescript
// ❌ 錯誤：假設使用數字 ID
const DOMAIN_GROUP_FIELDS = {
    customerName: '1000001',  // 假設
    group: '1000002',         // 假設
};
```

**正確做法:**
```typescript
// ✅ 正確：先透過 debug 端點確認實際欄位名稱
const DOMAIN_GROUP_FIELDS = {
    customerName: '客戶名稱',
    group: '分組',
    meetingDate: '線上會議日期',
};
```

**預防措施:**
1. **新增 Ragic 資料表時，必須先建立 Debug 端點** 查看實際返回格式
2. 使用以下 Debug 端點模板：
```typescript
app.get('/api/{feature}/debug', async (req, res) => {
    const axios = require('axios');
    const response = await axios.get(
        `${config.ragic.baseUrl}/${config.ragic.tables.{tableName}}`,
        {
            params: { api: '' },
            headers: { Authorization: `Basic ${config.ragic.apiKey}` }
        }
    );
    res.json({
        sampleKeys: Object.keys(response.data),
        firstRecord: response.data[Object.keys(response.data)[0]]
    });
});
```

---

### 錯誤 2: 陣列欄位未正確處理

**問題描述:**
Ragic 某些欄位（如多選欄位）會返回陣列格式 `["CircularEco"]`，但代碼假設為字串。

**錯誤代碼:**
```typescript
// ❌ 錯誤：直接賦值
group: raw[DOMAIN_GROUP_FIELDS.group] || '',
```

**正確做法:**
```typescript
// ✅ 正確：使用 helper 函數處理陣列
const arrayToString = (val: any): string => {
    if (Array.isArray(val)) return val.join(', ');
    return val || '';
};

group: arrayToString(raw[DOMAIN_GROUP_FIELDS.group]),
```

**預防措施:**
1. Ragic 多選欄位（下拉選單允許多選）一定會返回陣列
2. 建議在 mapping 時統一使用 helper 函數處理不確定類型的欄位

---

### 錯誤 3: 類型不安全的函數

**問題描述:**
`buildRagicAttachmentUrl` 預期接收字串，但實際接收到陣列或物件，導致 `startsWith is not a function` 錯誤。

**錯誤代碼:**
```typescript
// ❌ 錯誤：假設輸入一定是字串
private buildRagicAttachmentUrl(attachmentValue: string | undefined): string {
    if (attachmentValue.startsWith('http://')) { ... }  // 直接調用 startsWith
}
```

**正確做法:**
```typescript
// ✅ 正確：處理所有可能的輸入類型
private buildRagicAttachmentUrl(attachmentValue: any): string {
    if (!attachmentValue) return '';
    
    // 處理陣列（取第一個元素）
    if (Array.isArray(attachmentValue)) {
        attachmentValue = attachmentValue[0];
        if (!attachmentValue) return '';
    }
    
    // 轉換為字串
    const valueStr = String(attachmentValue);
    if (!valueStr) return '';

    if (valueStr.startsWith('http://') || valueStr.startsWith('https://')) {
        return valueStr;
    }
    // ...
}
```

**預防措施:**
1. 來自外部 API 的資料，輸入類型應設為 `any`
2. 在函數開頭加入類型檢查和轉換邏輯
3. 處理陣列、null、undefined 等邊界情況

---

### 錯誤 4: try-catch 語法不完整

**問題描述:**
新增 `try {` 區塊但忘記加入 `catch` 區塊，導致 TypeScript 編譯錯誤。

**錯誤代碼:**
```typescript
// ❌ 錯誤：缺少 catch
async function example() {
    try {
        const data = await fetchData();
        return data;
    }
    // 缺少 catch！

    // 下一個函數...
}
```

**正確做法:**
```typescript
// ✅ 正確：完整的 try-catch 結構
async function example() {
    try {
        const data = await fetchData();
        return data;
    } catch (error: any) {
        logger.error('Function failed', { 
            error: error?.message || error,
            stack: error?.stack 
        });
        throw error;
    }
}
```

**預防措施:**
1. 新增 try 時，**立即新增 catch**，不要等到寫完中間邏輯
2. 修改現有函數時，確認沒有破壞已有的區塊結構
3. **每次修改後執行 `npm run build`** 驗證語法

---

### 錯誤 5: LIFF URL 配置錯誤

**問題描述:**
使用直接 URL 而非 LIFF URL，導致頁面在外部瀏覽器開啟而非 LINE App 內。

**錯誤代碼:**
```typescript
// ❌ 錯誤：使用直接 URL（會在外部瀏覽器開啟）
const liffUrl = `${config.baseUrl}/public/domain-groups.html`;
```

**正確做法:**
```typescript
// ✅ 正確：使用 LIFF URL（會在 LINE App 內開啟）
const liffUrl = 'https://liff.line.me/2008916301-mOzt2WbV?page=domain-groups';
```

**預防措施:**
1. 確認 `public/index.html` 的路由 switch 中有對應的 case
2. 所有 LINE Bot 按鈕的 URI 都應使用 `liff.line.me` 格式
3. 確認目標 HTML 頁面已載入 LIFF SDK 並初始化

---

## 📋 Ragic 新增資料表 SOP

當需要整合新的 Ragic 資料表時，請依照以下步驟：

### Step 1: 配置資料表路徑
```typescript
// src/config/env.ts
tables: {
    // ...
    newTable: 'forms2/XX',  // 新增資料表路徑
}
```

### Step 2: 新增 Debug 端點查看欄位格式
```typescript
// 暫時新增，確認欄位後移除
app.get('/api/new-feature/debug', async (req, res) => {
    // ... 查看實際返回格式
});
```

### Step 3: 部署並檢查實際欄位
```bash
npm run build && git add -A && git commit -m "debug: 檢查新資料表欄位" && git push
# 等待部署後呼叫 /api/new-feature/debug
```

### Step 4: 根據實際欄位定義 FIELD 常數
```typescript
const NEW_TABLE_FIELDS = {
    // 使用 debug 返回的實際欄位名稱
    fieldName: '實際中文欄位名',
};
```

### Step 5: 實作 mapping 邏輯（處理陣列）
```typescript
const arrayToString = (val: any) => {
    if (Array.isArray(val)) return val.join(', ');
    return val || '';
};

const mapped = rawData.map((raw) => ({
    field: arrayToString(raw[NEW_TABLE_FIELDS.fieldName]),
}));
```

### Step 6: 移除 Debug 端點
```bash
# 移除 debug 端點並部署正式版本
```

---

## 📋 LINE LIFF 新增頁面 SOP

當需要新增 LIFF 頁面時：

### Step 1: 建立 HTML 頁面
- 載入 LIFF SDK: `<script src="https://static.line-scdn.net/liff/edge/2/sdk.js"></script>`
- 初始化 LIFF: `await liff.init({ liffId: '2008916301-mOzt2WbV' });`

### Step 2: 新增路由到 index.html
```javascript
// public/index.html
switch(page) {
    // ...existing cases...
    case 'new-page':
        targetPage = '/public/new-page.html';
        break;
}
```

### Step 3: 使用 LIFF URL 格式
```typescript
// commandHandler.ts
const newPageLiffUrl = `${liffBaseUrl}?page=new-page`;
```

---

## ✅ 開發檢查清單

部署前必須確認：

- [ ] `npm run build` 編譯成功
- [ ] 新增的 try 區塊有對應的 catch
- [ ] 來自 API 的欄位使用正確的鍵名（已透過 debug 確認）
- [ ] 陣列欄位有使用 `arrayToString` 處理
- [ ] LIFF 頁面使用 `liff.line.me` URL 格式
- [ ] `public/index.html` 已新增路由 case
- [ ] 移除所有 debug 端點

---

## 📚 相關參考

- Ragic API 文檔: https://www.ragic.com/intl/zh-TW/doc-api
- LINE LIFF 文檔: https://developers.line.biz/en/docs/liff/
