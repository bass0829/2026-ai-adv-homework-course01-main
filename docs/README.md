# Flower Shop 專案文件

## 專案介紹

Flower Shop 是一個花卉商品電商示範網站，將伺服器渲染頁面與 JSON API 放在同一個 Express 應用。前台涵蓋商品瀏覽、商品詳情、購物車、結帳、訂單查詢及登入註冊；管理介面涵蓋商品 CRUD 與訂單列表/詳情。付款端點目前只把訂單狀態改成成功或失敗，不會呼叫銀行、信用卡或第三方支付服務。

資料儲存在專案根目錄的 `database.sqlite`。首次載入資料模組時會建立資料表、管理員帳號與八筆示範商品。產品圖片與字型來自外部 URL；Vue 3 也由 unpkg CDN 載入。

## 技術棧

| 層次 | 技術 | 專案中的用途 |
|---|---|---|
| 執行環境 | Node.js / CommonJS | `server.js`、Express 模組 |
| HTTP | Express 4、cors | 頁面、靜態資源、REST API、中介層 |
| View | EJS | `views/pages` 內容頁及前台/後台 layout |
| 前端互動 | Vue 3 global build | `public/js/pages` 中各頁面的互動 |
| 樣式 | Tailwind CSS 4 CLI | `public/css/input.css` 編譯輸出至 `public/css/output.css` |
| 資料庫 | better-sqlite3 / SQLite | 同步 SQL、交易、WAL 與 foreign keys |
| 認證 | bcrypt、jsonwebtoken | 密碼雜湊與 HS256 JWT |
| 識別碼 | uuid | 使用者、商品、購物車項目、訂單 UUID |
| 測試 | Vitest、Supertest | 以 HTTP 方式測試 API |
| API 描述 | swagger-jsdoc | 從 route JSDoc 產生 OpenAPI 3.0.3 JSON |

## 快速開始

在專案根目錄執行：

```sh
npm install
```

建立本機 `.env`，至少設定 JWT secret：

```sh
cat > .env <<'EOF'
JWT_SECRET=replace-with-a-long-random-secret
PORT=3001
FRONTEND_URL=http://localhost:3001
ADMIN_EMAIL=admin@hexschool.com
ADMIN_PASSWORD=12345678
EOF
```

啟動（會先建置壓縮 CSS）：

```sh
npm start
```

開啟 `http://localhost:3001`。開發時可在另一個終端執行 `npm run dev:css` 監看樣式，並執行 `npm run dev:server` 啟動伺服器。伺服器直接啟動時若沒有 `JWT_SECRET` 會退出；`PORT` 預設 3001。

預設種子管理員為 `admin@hexschool.com` / `12345678`。部署或共用環境務必用環境變數覆寫，且首次初始化後修改這兩項不會自動更新既有使用者密碼或 email，因為 seed 僅在該 email 尚不存在時插入。

## 常用指令

| 指令 | 說明 |
|---|---|
| `npm start` | CSS production build + `node server.js` |
| `npm run dev:server` | 直接啟動伺服器 |
| `npm run dev:css` | Tailwind CLI watch |
| `npm run css:build` | Tailwind 壓縮輸出 |
| `npm test` | Vitest 一次性測試 |
| `npm run openapi` | 寫出根目錄 `openapi.json` |

## 文件索引

| 文件 | 內容 |
|---|---|
| [ARCHITECTURE.md](./ARCHITECTURE.md) | 啟動、目錄、路由、回應格式、認證、schema、資料流 |
| [DEVELOPMENT.md](./DEVELOPMENT.md) | 命名、模組、擴充步驟、環境變數、JSDoc、計畫歸檔 |
| [FEATURES.md](./FEATURES.md) | 各功能行為、參數、驗證、錯誤及完成狀態 |
| [TESTING.md](./TESTING.md) | 測試檔案、順序、輔助函式、撰寫指南與陷阱 |
| [CHANGELOG.md](./CHANGELOG.md) | 專案變更記錄 |
| [../AGENTS.md](../AGENTS.md) | AI/協作者專案規則與文件入口 |

## 執行限制與注意事項

- `npm start` 及 `npm run dev:server` 都需要 `JWT_SECRET`；`npm test` 載入 `app.js`，但 `server.js` 的啟動檢查不會執行。登入/註冊簽 token 時仍需要有效 secret。
- 沒有 `.env.example`；以上變數表及指令依目前程式碼整理。
- 購物車匿名識別碼由瀏覽器 `localStorage` 產生並隨 API 請求送出，伺服器沒有 session store 或登入後購物車合併流程。
- 測試使用真實 SQLite 檔案而非記憶體資料庫，測試資料可能留在 `database.sqlite`；不要將含個人或重要資料的 DB 用於測試。
