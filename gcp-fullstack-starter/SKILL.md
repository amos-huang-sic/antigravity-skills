---
name: GCP Full-Stack Starter Kit
description: 一站式 GCP 全端專案模板，涵蓋安全性、環境變數、CI/CD、Cloud Run 成本優化、Firestore 整合、除錯監控等最佳實踐。適用於 Node.js/TypeScript 後端服務開發。
---

# 🚀 GCP Full-Stack Starter Kit

[![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Cloud Run](https://img.shields.io/badge/Cloud%20Run-GCP-4285F4?logo=googlecloud&logoColor=white)](https://cloud.google.com/run)
[![Firestore](https://img.shields.io/badge/Firestore-Database-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/docs/firestore)
[![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)

---

## 📋 快速導覽

| 領域 | 熟練程度 | 技術棧 |
|------|----------|--------|
| 🔒 網站安全性 | 精通 | Helmet, Rate Limiting, CORS, Signature Verification |
| 🔑 環境變數管理 | 精通 | `.env`, Secret Manager, env-vars.yaml |
| 🚀 CI/CD 自動化 | 熟悉 | GitHub Actions, Cloud Build, Multi-stage Docker |
| 🎨 操作界面優化 | 熟悉 | Express Static, LIFF, Admin Panel |
| 💰 Cloud Run 成本節省 | 精通 | Memory, Min/Max Instances, Timeout |
| 🐛 自動除錯工程師 | 熟悉 | Structured Logging, Error Reporting, Alerting |
| 🗄️ Firestore 資料庫 | 熟悉 | Collections, Queries, TTL Cache |
| ☁️ GCP 服務整合 | 精通 | Gemini AI, Cloud Run, SMTP, Secret Manager |
| 📊 GA4 分析追蹤 | 熟悉 | GA4, Google Tag Manager, Custom Events, Conversions |

---

## 🔒 1. 網站安全性 (Security)

> [!IMPORTANT]
> 所有對外服務都必須實作以下安全措施

### 必要安全中間件

```typescript
// src/index.ts
import helmet from 'helmet';
import rateLimit from 'express-rate-limit';

// Helmet 安全標頭
app.use(helmet({
    contentSecurityPolicy: false, // Webhook 需要
    crossOriginEmbedderPolicy: false,
}));

// Rate Limiting (每 IP 每分鐘 100 次)
const limiter = rateLimit({
    windowMs: 60 * 1000,
    max: 100,
    message: { error: 'Too many requests' },
    standardHeaders: true,
    legacyHeaders: false,
});
app.use(limiter);
```

### 安全檢查清單

| 項目 | 狀態 | 說明 |
|------|------|------|
| Helmet headers | ✅ | XSS, MIME-type sniffing 防護 |
| Rate limiting | ✅ | 防止 DDoS / 暴力破解 |
| CORS 白名單 | ✅ | 限制允許的 domain |
| API 來源驗證 | ✅ | 驗證 Referer/Origin header |
| Webhook 簽名驗證 | ✅ | LINE/Circle signature 驗證 |
| 環境變數加密 | ✅ | 使用 Secret Manager |

### API 來源驗證範例

```typescript
const validateApiSource = (req: Request, res: Response, next: NextFunction) => {
    const referer = req.headers.referer || req.headers.origin || '';
    const allowedDomains = [
        process.env.BASE_URL,
        'https://liff.line.me',
    ];
    
    const isAllowed = allowedDomains.some(domain => 
        domain && referer.includes(domain)
    );
    
    if (!isAllowed) {
        return res.status(403).json({ error: 'Forbidden' });
    }
    next();
};
```

---

## 🔑 2. 環境變數管理 (Environment Variables)

### 📁 檔案結構

```
project/
├── .env                 # 本地開發（勿提交）
├── .env.example         # 環境變數模板（提交）
├── .env.calendar        # 特殊服務設定（選用）
├── env-vars.yaml        # Cloud Run 環境變數參考
└── .gitignore           # 排除敏感檔案
```

### .env.example 模板

```bash
# ========== Server ==========
PORT=3310
NODE_ENV=development
BASE_URL=https://your-service.asia-east1.run.app

# ========== LINE Bot ==========
LINE_CHANNEL_ACCESS_TOKEN=your_token
LINE_CHANNEL_SECRET=your_secret

# ========== AI Services ==========
GEMINI_API_KEY=your_gemini_key
GEMINI_MODEL=gemini-2.0-flash

# ========== Database ==========
# Firestore 使用 ADC，不需要額外設定
# 若需要 Service Account: GOOGLE_APPLICATION_CREDENTIALS=./serviceAccountKey.json

# ========== External APIs ==========
RAGIC_API_KEY=your_ragic_key
RAGIC_BASE_URL=https://ap8.ragic.com/yourcompany

# ========== SMTP (Email) ==========
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
SMTP_FROM=your_email@gmail.com

# ========== Admin ==========
ADMIN_LINE_USER_IDS=U123,U456
ALERT_LINE_USER_ID=U123

# ========== Cloud Storage ==========
GCS_BUCKET_NAME=your-bucket
```

### 環境變數載入順序

1. **本地開發**: `.env` → `dotenv.config()`
2. **Cloud Run**: `--set-env-vars` + `--set-secrets`
3. **驗證**: 啟動時檢查必要變數

```typescript
// src/config/env.ts
const requiredEnvVars = [
    'LINE_CHANNEL_ACCESS_TOKEN',
    'LINE_CHANNEL_SECRET',
    'GEMINI_API_KEY',
];

export const validateEnv = () => {
    const missing = requiredEnvVars.filter(key => !process.env[key]);
    if (missing.length > 0) {
        throw new Error(`Missing env vars: ${missing.join(', ')}`);
    }
};
```

### Secret Manager 整合

> [!TIP]
> 敏感資訊使用 GCP Secret Manager，不要寫在 env-vars.yaml

```bash
# 建立 Secret
gcloud secrets create LINE_CHANNEL_ACCESS_TOKEN --replication-policy="automatic"
echo -n "your-token" | gcloud secrets versions add LINE_CHANNEL_ACCESS_TOKEN --data-file=-

# 部署時引用
gcloud run deploy SERVICE_NAME \
    --set-secrets "LINE_CHANNEL_ACCESS_TOKEN=LINE_CHANNEL_ACCESS_TOKEN:latest"
```

---

## 🚀 3. CI/CD 自動化部署

### GitHub Actions 工作流程

```yaml
# .github/workflows/deploy.yml
name: Deploy to Cloud Run

on:
  push:
    branches: [main]
  workflow_dispatch:

env:
  PROJECT_ID: your-gcp-project-id
  SERVICE: your-service-name
  REGION: asia-east1

jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write

    steps:
      - uses: actions/checkout@v4

      - name: Google Auth
        uses: google-github-actions/auth@v2
        with:
          credentials_json: ${{ secrets.GCP_SA_KEY }}

      - name: Setup Cloud SDK
        uses: google-github-actions/setup-gcloud@v2

      - name: Configure Docker
        run: gcloud auth configure-docker --quiet

      - name: Build and Push
        run: |
          docker build -t gcr.io/${{ env.PROJECT_ID }}/${{ env.SERVICE }}:${{ github.sha }} .
          docker push gcr.io/${{ env.PROJECT_ID }}/${{ env.SERVICE }}:${{ github.sha }}

      - name: Deploy to Cloud Run
        run: |
          gcloud run deploy ${{ env.SERVICE }} \
            --image gcr.io/${{ env.PROJECT_ID }}/${{ env.SERVICE }}:${{ github.sha }} \
            --region ${{ env.REGION }} \
            --platform managed \
            --allow-unauthenticated \
            --port 8080 \
            --memory 512Mi \
            --min-instances 0 \
            --max-instances 3 \
            --timeout 300 \
            --set-env-vars "NODE_ENV=production" \
            --set-secrets "API_KEY=API_KEY:latest"
```

### Multi-Stage Dockerfile

```dockerfile
# Build stage
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY tsconfig.json ./
COPY src ./src
RUN npm run build

# Production stage
FROM node:20-alpine AS production
WORKDIR /app
RUN apk add --no-cache curl
COPY package*.json ./
RUN npm ci --only=production
COPY --from=builder /app/dist ./dist
COPY public ./public
COPY data ./data

ENV NODE_ENV=production
ENV PORT=8080
EXPOSE 8080
CMD ["node", "dist/index.js"]
```

### GitHub Secrets 設定

| Secret 名稱 | 說明 |
|-------------|------|
| `GCP_SA_KEY` | Service Account JSON |
| `ADMIN_LINE_USER_IDS` | 管理員 LINE User IDs |

---

## 🎨 4. 操作界面最佳實踐

### Express 靜態檔案服務

```typescript
import path from 'path';

// 靜態檔案
const publicPath = path.resolve(__dirname, '..', 'public');
app.use('/public', express.static(publicPath));

// 特殊路由
app.get('/vote/:pollId', (req, res) => {
    res.sendFile(path.join(publicPath, 'poll-vote.html'));
});
```

### 健康檢查端點

```typescript
app.get('/health', (req, res) => {
    res.json({
        status: 'healthy',
        timestamp: new Date().toISOString(),
        uptime: process.uptime(),
        version: process.env.npm_package_version || '1.0.0',
    });
});
```

### Admin Panel 結構

```
public/
├── admin/
│   ├── index.html      # 管理後台首頁
│   ├── cache.html      # 快取管理
│   └── logs.html       # 日誌查看
├── css/
│   └── style.css
├── js/
│   └── admin.js
└── index.html          # LIFF 首頁
```

---

## 💰 5. Cloud Run 成本優化

### 推薦配置

| 設定 | 值 | 節省效果 |
|------|-----|---------|
| Memory | 256Mi~512Mi | 節省 50%+ |
| Min Instances | 0 | 閒置不計費 |
| Max Instances | 3-10 | 防止意外費用 |
| CPU | 1 | 一般應用足夠 |
| Timeout | 60-300s | 依據需求 |
| Concurrency | 80-250 | 提高利用率 |

### 部署指令

```bash
gcloud run deploy SERVICE_NAME \
    --memory 256Mi \
    --min-instances 0 \
    --max-instances 3 \
    --timeout 60 \
    --concurrency 100 \
    --cpu 1
```

> [!WARNING]
> `min-instances=0` 會有冷啟動延遲（約 2-5 秒），對即時性要求高的服務考慮設為 1

### 成本監控

```bash
# 查看服務配置
gcloud run services describe SERVICE_NAME --region REGION

# 監控計費
gcloud billing accounts list
```

---

## 🐛 6. 除錯與監控

### Structured Logging

```typescript
// src/utils/logger.ts
const logger = {
    info: (message: string, meta?: object) => {
        console.log(JSON.stringify({
            severity: 'INFO',
            message,
            ...meta,
            timestamp: new Date().toISOString(),
        }));
    },
    error: (message: string, meta?: object) => {
        console.error(JSON.stringify({
            severity: 'ERROR',
            message,
            ...meta,
            timestamp: new Date().toISOString(),
        }));
    },
    debug: (message: string, meta?: object) => {
        if (process.env.NODE_ENV !== 'production') {
            console.log(JSON.stringify({
                severity: 'DEBUG',
                message,
                ...meta,
            }));
        }
    },
};

export { logger };
```

### Error Alerting

```typescript
// src/services/emergencyService.ts
export const sendAlert = async (title: string, message: string, severity: 'info' | 'warning' | 'error') => {
    const alertUserId = process.env.ALERT_LINE_USER_ID;
    if (!alertUserId) return;

    const emoji = severity === 'error' ? '🚨' : severity === 'warning' ? '⚠️' : 'ℹ️';
    
    await lineService.pushMessage(alertUserId, {
        type: 'text',
        text: `${emoji} ${title}\n\n${message}`,
    });
};
```

### 全域錯誤處理

```typescript
// 未捕獲 Promise 錯誤
process.on('unhandledRejection', (reason, promise) => {
    logger.error('Unhandled Rejection', { reason, promise });
    sendAlert('⚠️ Unhandled Rejection', String(reason), 'error');
});

// 未捕獲例外
process.on('uncaughtException', (error) => {
    logger.error('Uncaught Exception', { error: error.message, stack: error.stack });
    sendAlert('🚨 Uncaught Exception', error.message, 'error');
    process.exit(1);
});
```

---

## 🗄️ 7. Firestore 資料庫整合

### 初始化

```typescript
// src/services/firestoreService.ts
import { Firestore } from '@google-cloud/firestore';

const COLLECTIONS = {
    CACHE: 'cache',
    SESSIONS: 'sessions',
    LOGS: 'operation_logs',
    CONTACTS: 'contacts',
};

class FirestoreService {
    private db: Firestore;
    
    constructor() {
        this.db = new Firestore();
    }

    async init() {
        // 測試連線
        await this.db.collection('_health').doc('ping').set({
            timestamp: new Date(),
        });
    }
}

export const firestoreService = new FirestoreService();
```

### 常用模式

#### TTL 快取

```typescript
async setCache(key: string, value: any, ttlSeconds: number) {
    const expiresAt = new Date(Date.now() + ttlSeconds * 1000);
    await this.db.collection(COLLECTIONS.CACHE).doc(key).set({
        value,
        expiresAt,
        createdAt: new Date(),
    });
}

async getCache<T>(key: string): Promise<T | null> {
    const doc = await this.db.collection(COLLECTIONS.CACHE).doc(key).get();
    if (!doc.exists) return null;
    
    const data = doc.data()!;
    if (data.expiresAt.toDate() < new Date()) {
        await this.deleteCache(key);
        return null;
    }
    return data.value as T;
}
```

#### Session 管理

```typescript
async setSession(sessionKey: string, data: SessionData) {
    await this.db.collection(COLLECTIONS.SESSIONS).doc(sessionKey).set({
        ...data,
        createdAt: new Date(),
    });
}
```

### 索引設定

```json
// firestore.indexes.json
{
  "indexes": [
    {
      "collectionGroup": "contacts",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "createdBy", "order": "ASCENDING" },
        { "fieldPath": "createdAt", "order": "DESCENDING" }
      ]
    }
  ]
}
```

---

## ☁️ 8. GCP 服務整合

### Gemini AI

```typescript
// src/services/geminiService.ts
import { GoogleGenAI } from '@google/generative-ai';

const genAI = new GoogleGenAI({ apiKey: process.env.GEMINI_API_KEY });

export const generateContent = async (prompt: string) => {
    const model = genAI.getGenerativeModel({
        model: process.env.GEMINI_MODEL || 'gemini-2.0-flash',
    });
    
    const result = await model.generateContent(prompt);
    return result.response.text();
};
```

### Cloud Storage

```typescript
// src/services/storageService.ts
import { Storage } from '@google-cloud/storage';

const storage = new Storage();
const bucket = storage.bucket(process.env.GCS_BUCKET_NAME!);

export const uploadFile = async (buffer: Buffer, filename: string) => {
    const file = bucket.file(filename);
    await file.save(buffer, {
        contentType: 'image/jpeg',
        public: false,
    });
    return `gs://${bucket.name}/${filename}`;
};
```

### SMTP Email

```typescript
// src/services/emailService.ts
import nodemailer from 'nodemailer';

const transporter = nodemailer.createTransport({
    host: process.env.SMTP_HOST,
    port: parseInt(process.env.SMTP_PORT || '587'),
    secure: process.env.SMTP_SECURE === 'true',
    auth: {
        user: process.env.SMTP_USER,
        pass: process.env.SMTP_PASS,
    },
});

export const sendEmail = async (to: string, subject: string, html: string) => {
    await transporter.sendMail({
        from: process.env.SMTP_FROM,
        to,
        subject,
        html,
    });
};
```

### Google Calendar

```typescript
// src/services/calendarService.ts
import { google } from 'googleapis';

const getCalendarClient = () => {
    const keyJson = Buffer.from(
        process.env.GOOGLE_SERVICE_ACCOUNT_KEY || '',
        'base64'
    ).toString('utf-8');
    
    const auth = new google.auth.GoogleAuth({
        credentials: JSON.parse(keyJson),
        scopes: ['https://www.googleapis.com/auth/calendar'],
    });
    
    return google.calendar({ version: 'v3', auth });
};
```

---

## 📊 9. GA4 + Google Tag Manager 分析追蹤

> [!TIP]
> 使用 GA4 + GTM 組合可以靈活追蹤用戶行為，不需要每次改動都重新部署

### 架構概覽

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Website   │────▶│     GTM     │────▶│     GA4     │
└─────────────┘     └─────────────┘     └─────────────┘
       │                   │                   │
       │                   ├── Page Views      ├── 報表
       │                   ├── Custom Events   ├── 漏斗分析
       └── dataLayer ─────▶├── Conversions     └── 歸因分析
```

### Step 1: 建立 GA4 資源

1. 前往 [Google Analytics](https://analytics.google.com/)
2. 建立新資源 → 選擇 GA4
3. 取得 **Measurement ID** (格式: `G-XXXXXXXXXX`)

### Step 2: 設定 Google Tag Manager

1. 前往 [tagmanager.google.com](https://tagmanager.google.com/)
2. 建立容器 → 選擇 Web
3. 取得 **GTM ID** (格式: `GTM-XXXXXXX`)

### Step 3: 嵌入追蹤碼

```html
<!-- public/index.html -->
<head>
    <!-- Google Tag Manager -->
    <script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
    new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
    j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
    'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
    })(window,document,'script','dataLayer','GTM-XXXXXXX');</script>
    <!-- End Google Tag Manager -->
</head>
<body>
    <!-- Google Tag Manager (noscript) -->
    <noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-XXXXXXX"
    height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
    <!-- End Google Tag Manager (noscript) -->
</body>
```

### Step 4: GTM 設定 GA4 Configuration Tag

| 設定項目 | 值 |
|----------|----|
| Tag Type | Google Analytics: GA4 Configuration |
| Measurement ID | `G-XXXXXXXXXX` |
| Trigger | All Pages |

### 自訂事件追蹤

#### 前端 dataLayer 推送

```typescript
// public/js/analytics.ts
declare global {
    interface Window {
        dataLayer: any[];
    }
}

// 初始化
window.dataLayer = window.dataLayer || [];

// 追蹤自訂事件
export const trackEvent = (
    eventName: string, 
    eventParams?: Record<string, any>
) => {
    window.dataLayer.push({
        event: eventName,
        ...eventParams,
    });
};

// 範例：追蹤按鈕點擊
trackEvent('button_click', {
    button_name: 'submit_form',
    page_location: window.location.href,
});

// 範例：追蹤表單提交
trackEvent('form_submit', {
    form_name: 'contact_form',
    form_destination: 'sales@company.com',
});

// 範例：追蹤購買轉換
trackEvent('purchase', {
    transaction_id: 'T12345',
    value: 99.99,
    currency: 'TWD',
    items: [{
        item_id: 'SKU001',
        item_name: 'Premium Plan',
        price: 99.99,
    }],
});
```

### 常用事件清單

| 事件名稱 | 用途 | 建議參數 |
|----------|------|----------|
| `page_view` | 頁面瀏覽 | `page_title`, `page_location` |
| `sign_up` | 註冊完成 | `method` |
| `login` | 登入 | `method` |
| `search` | 搜尋 | `search_term` |
| `view_item` | 查看項目 | `item_id`, `item_name`, `value` |
| `add_to_cart` | 加入購物車 | `items`, `value`, `currency` |
| `begin_checkout` | 開始結帳 | `items`, `value`, `currency` |
| `purchase` | 購買完成 | `transaction_id`, `value`, `items` |
| `generate_lead` | 潛在客戶 | `value`, `currency` |

### GTM 觸發器設定範例

#### 自訂事件觸發器

| 設定項目 | 值 |
|----------|----|
| Trigger Type | Custom Event |
| Event Name | `button_click` |
| Fire on | All Custom Events |

#### GA4 Event Tag

| 設定項目 | 值 |
|----------|----|
| Tag Type | Google Analytics: GA4 Event |
| Configuration Tag | 選擇已建立的 GA4 Config |
| Event Name | `{{Event}}` 或自訂名稱 |
| Event Parameters | 使用 dataLayer 變數 |

### 轉換目標設定

1. **GA4 後台** → 管理 → 轉換
2. 新增轉換事件：
   - `sign_up` - 註冊轉換
   - `purchase` - 購買轉換
   - `generate_lead` - 潛客轉換

### Server-Side Tracking (進階)

```typescript
// src/services/analyticsService.ts
import { BetaAnalyticsDataClient } from '@google-analytics/data';

const GA_MEASUREMENT_ID = process.env.GA_MEASUREMENT_ID;
const GA_API_SECRET = process.env.GA_API_SECRET;

// Measurement Protocol - 伺服器端事件
export const trackServerEvent = async (
    clientId: string,
    eventName: string,
    params?: Record<string, any>
) => {
    const url = `https://www.google-analytics.com/mp/collect?measurement_id=${GA_MEASUREMENT_ID}&api_secret=${GA_API_SECRET}`;
    
    await fetch(url, {
        method: 'POST',
        body: JSON.stringify({
            client_id: clientId,
            events: [{
                name: eventName,
                params: {
                    ...params,
                    engagement_time_msec: 100,
                },
            }],
        }),
    });
};

// 範例：追蹤 API 呼叫
await trackServerEvent('user-123', 'api_call', {
    endpoint: '/api/resource',
    status: 'success',
});
```

### 環境變數

```bash
# .env.example 新增
GA_MEASUREMENT_ID=G-XXXXXXXXXX
GA_API_SECRET=your_api_secret
GTM_ID=GTM-XXXXXXX
```

### 除錯工具

| 工具 | 用途 |
|------|------|
| [GTM Preview Mode](https://tagmanager.google.com/) | 即時預覽標籤觸發 |
| [GA4 DebugView](https://analytics.google.com/) | 即時事件追蹤 |
| Chrome Extension: Tag Assistant | 驗證追蹤碼安裝 |

> [!IMPORTANT]
> 正式上線前務必使用 GTM Preview Mode 測試所有事件是否正確觸發

---

## 📦 專案初始化步驟

### 1. 建立專案結構

```bash
mkdir my-project && cd my-project
npm init -y
npm install express helmet express-rate-limit dotenv
npm install typescript @types/node @types/express ts-node -D
```

### 2. 安裝 GCP SDK

```bash
npm install @google-cloud/firestore @google-cloud/storage
npm install @google/generative-ai
npm install @line/bot-sdk
npm install nodemailer
```

### 3. 設定檔案

```bash
cp .env.example .env
# 編輯 .env 填入實際值
```

### 4. GitHub Secrets

```bash
# 在 GitHub Repo → Settings → Secrets 新增：
# - GCP_SA_KEY: Service Account JSON
```

### 5. 部署

```bash
git push origin main
# GitHub Actions 自動部署
```

---

## 🔧 開發命令

```bash
npm run dev       # 開發模式（熱重載）
npm run build     # 編譯 TypeScript
npm start         # 啟動生產環境
npm test          # 執行測試
```

---

## 📚 參考資源

| 資源 | 連結 |
|------|------|
| Cloud Run 文件 | [cloud.google.com/run/docs](https://cloud.google.com/run/docs) |
| Firestore 指南 | [firebase.google.com/docs/firestore](https://firebase.google.com/docs/firestore) |
| Gemini API | [ai.google.dev](https://ai.google.dev) |
| LINE Bot SDK | [github.com/line/line-bot-sdk-nodejs](https://github.com/line/line-bot-sdk-nodejs) |
| GitHub Actions | [docs.github.com/actions](https://docs.github.com/actions) |

---

> [!NOTE]
> 此 Skill 模板持續更新中，建議定期檢視最新最佳實踐。
