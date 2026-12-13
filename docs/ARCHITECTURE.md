# 架構與資料流

## 系統輪廓

這是單一 Node.js/Express 程序，同時提供 EJS HTML、`public/` 靜態檔與 `/api` JSON API。前端以多頁方式載入：Express route render EJS layout，layout 載入 Vue 3 global CDN、共用全域腳本與單一頁面 script。前端透過 `apiFetch()` 呼叫同源 API。伺服器路由直接以 `better-sqlite3` 同步 SQL 存取共用資料庫，沒有 ORM、repository 層、背景 worker 或獨立支付服務。

## 啟動流程

1. `server.js` 載入 `app.js`；`app.js` 先載入 dotenv，再載入 Express、middleware 與 `src/database.js`。
2. `src/database.js` 開啟根目錄 `database.sqlite`，設定 WAL 與 foreign keys，建立資料表，並在必要時建立種子管理員和商品。
3. Express 設定 EJS、`views` 路徑與 `public` 靜態目錄。
4. 註冊 CORS（origin 為 `FRONTEND_URL` 或 localhost:3001）、JSON/urlencoded parser、`sessionMiddleware`。
5. 依序掛載 auth、admin product、admin order、public product、cart、order API，之後掛載 page routes。
6. 未匹配路徑進入 API JSON 404 或前台 404 頁；最後由 `errorHandler` 處理拋出的錯誤。
7. 只有在 `server.js` 直接作為 entry 執行時才檢查 `JWT_SECRET` 並 listen；被測試 import 時只匯出 app。

`npm start` 會先執行 Tailwind build，再啟動伺服器。`npm run dev:server` 不會生成 CSS，因此需先有 `public/css/output.css`（或同時執行 CSS watch）。

## 目錄與檔案責任

| 路徑 | 用途與整合關係 |
|---|---|
| `app.js` | 組合 Express、全域 middleware、API/page routers、404 與錯誤處理；匯出 app 供 Supertest 使用。載入時也初始化 DB。 |
| `server.js` | Entry point；讀 `PORT`、要求 `JWT_SECRET` 後 listen。 |
| `package.json` / `package-lock.json` | 套件及 scripts / 鎖定版本。 |
| `src/database.js` | SQLite 連線、pragma、schema、seed；模組載入就執行初始化。 |
| `src/middleware/authMiddleware.js` | 驗證 Bearer JWT、確認 user id 還存在、設定 `req.user`。 |
| `src/middleware/adminMiddleware.js` | 依 `req.user.role` 限制 admin。 |
| `src/middleware/sessionMiddleware.js` | 將 `X-Session-Id` 複製到 `req.sessionId`，不建立/驗證 session。 |
| `src/middleware/errorHandler.js` | 統一處理未捕捉錯誤，採安全訊息及 `{data,error,message}`。 |
| `src/routes/authRoutes.js` | 註冊、登入、個人資料。 |
| `src/routes/productRoutes.js` | 公開商品列表及詳情。 |
| `src/routes/cartRoutes.js` | JWT/session 雙模式購物車。 |
| `src/routes/orderRoutes.js` | 建立/查詢/模擬付款（登入必須）。 |
| `src/routes/adminProductRoutes.js` | 管理員商品 CRUD。 |
| `src/routes/adminOrderRoutes.js` | 管理員訂單列表及詳情。 |
| `src/routes/pageRoutes.js` | 將網站 URL 對應到 EJS 頁面與 layout locals。 |
| `views/layouts/front.ejs` | 前台共用框架、共用腳本與 pageScript。 |
| `views/layouts/admin.ejs` | 後台共用框架、共用腳本與 pageScript。 |
| `views/pages/` | 前台頁面模板；`views/pages/admin/` 為後台頁面模板。 |
| `views/partials/` | head、header、footer、通知、後台導覽等 EJS partial。 |
| `public/js/api.js` | `apiFetch` 包裝 fetch、補認證標頭、401 導回登入及轉換非成功回應為 throw。 |
| `public/js/auth.js` | localStorage token/user/session 管理、前端登入/管理員檢查。 |
| `public/js/header-init.js` | 初始化導覽、登入者資訊、訂單連結及購物車 badge。 |
| `public/js/notification.js` | Toast 通知。 |
| `public/js/pages/` | 每個頁面的 Vue app；檔名由 pageRoutes 的 `pageScript` 決定。 |
| `public/css/input.css` | Tailwind 輸入檔。 |
| `public/css/output.css` | Tailwind CLI 生成的瀏覽器樣式檔。 |
| `tests/` | API 測試、共用 setup。 |
| `vitest.config.js` | globals、序列執行及指定測試順序。 |
| `swagger-config.js` | OpenAPI 基礎設定與路由掃描路徑。 |
| `generate-openapi.js` | 執行 swagger-jsdoc 並寫入 `openapi.json`。 |
| `docs/` | 維護文件、開發計畫與歸檔。 |

## API 路由總覽

API 成功與多數 route 自行產生的錯誤均使用 `{ data, error, message }`。`authMiddleware`、`adminMiddleware` 是 route 層認證；API router 在 `app.js` 中掛載。表中「認證」描述伺服器實際要求。

| 前綴 | Router 檔案 | 認證 | 端點 |
|---|---|---|---|
| `/api/auth` | `src/routes/authRoutes.js` | register/login 公開；profile Bearer JWT | `POST /register`、`POST /login`、`GET /profile` |
| `/api/products` | `src/routes/productRoutes.js` | 公開 | `GET /`、`GET /:id` |
| `/api/cart` | `src/routes/cartRoutes.js` | 雙模式：有效 Bearer JWT 或 `X-Session-Id` | `GET /`、`POST /`、`PATCH /:itemId`、`DELETE /:itemId` |
| `/api/orders` | `src/routes/orderRoutes.js` | router 全部需 Bearer JWT | `POST /`、`GET /`、`GET /:id`、`PATCH /:id/pay` |
| `/api/admin/products` | `src/routes/adminProductRoutes.js` | Bearer JWT + admin role | `GET /`、`POST /`、`PUT /:id`、`DELETE /:id` |
| `/api/admin/orders` | `src/routes/adminOrderRoutes.js` | Bearer JWT + admin role | `GET /`、`GET /:id` |

`GET /api/products`、兩個 admin list 支援分頁：`page` 最低為 1，`limit` 預設 10、限制 1 到 100；公開前台頁面一次請求 9 筆。admin orders 的 `status` 只在值為 `pending|paid|failed` 時套用條件，未知值會忽略篩選。

## 統一回應格式

成功例：

```json
{
  "data": { "id": "uuid", "name": "粉色玫瑰花束" },
  "error": null,
  "message": "成功"
}
```

錯誤例：

```json
{
  "data": null,
  "error": "NOT_FOUND",
  "message": "商品不存在"
}
```

列表通常將主體放在 `data.products` / `data.orders` / `data.items`，分頁放在 `data.pagination`；購物車額外回傳 `data.total`。未捕捉例外由 error handler 回傳 `error: "INTERNAL_ERROR"`，但也會保留實際 HTTP status（錯誤處理訊息依 status 安全化）。並非每條路由都透過此 handler；明確驗證錯誤由 route 自行指定 error code。

## 認證與授權

註冊及登入使用 bcrypt hash/compare，成功後以 `jsonwebtoken` 簽發 payload `{ userId, email, role }`，`expiresIn: '7d'`。未指定 secret rotation/refresh token。`authMiddleware` 僅接受以 `Bearer ` 開頭的 Authorization header，呼叫 `jwt.verify` 並限定 `algorithms: ['HS256']`，再查詢 users 表確認 id 尚存在；成功時 `req.user` 為 `{ userId, email, role }`。JWT 上 role 被直接放入 request，middleware 不會再從 DB 載入最新 role。

缺少/格式不符 Authorization、無效/過期 token、user 不存在均回 401。管理路由先跑 auth 再跑 admin middleware；authenticated 但 role 非 admin 回 403。頁面路由本身不保護後台 HTML；管理頁面的前端 `Auth.requireAdmin` 只是 UI 導向，真正的 API 權限由伺服器 middleware 執行。

購物車先由全域 middleware 讀取 `X-Session-Id`。cart router 的 dualAuth 優先驗證 Bearer JWT；若帶無效 Bearer 立即 401，不會降級使用 session。若沒有 Bearer，僅檢查 session header 是否存在，不驗證格式、簽章或建立 server-side session。owner 條件選擇 `user_id` 或 `session_id`。登入後不會自動搬移匿名購物車。

前端 localStorage key 為 `flower_token`、`flower_user`、`flower_session_id`；`apiFetch` 每次呼叫都送 X-Session-Id，登入後再加 Bearer。任何 API 回 401，apiFetch 清除 token/user 並導向 `/login`，因此也會把其他端點的 401 視作登入失效。

## 資料庫 schema

連線檔案固定為 `path.join(__dirname, '..', 'database.sqlite')`，無環境變數可改路徑。初始化開啟 WAL 與 `foreign_keys = ON`。除下列約束外，沒有索引、cascade delete 或 migration framework。

| 表 | 欄位（SQLite 型別） | 約束/意義 |
|---|---|---|
| `users` | `id TEXT`, `email TEXT`, `password_hash TEXT`, `name TEXT`, `role TEXT`, `created_at TEXT` | id PK；email UNIQUE NOT NULL；password_hash/name NOT NULL；role NOT NULL DEFAULT `user` 且 CHECK `user/admin`；created_at NOT NULL DEFAULT `datetime('now')`。 |
| `products` | `id TEXT`, `name TEXT`, `description TEXT`, `price INTEGER`, `stock INTEGER`, `image_url TEXT`, `created_at TEXT`, `updated_at TEXT` | id PK；name NOT NULL；price NOT NULL CHECK > 0；stock NOT NULL DEFAULT 0 CHECK >= 0；created_at/updated_at NOT NULL DEFAULT now；文字內容可 NULL。 |
| `cart_items` | `id TEXT`, `session_id TEXT`, `user_id TEXT`, `product_id TEXT`, `quantity INTEGER` | id PK；quantity NOT NULL DEFAULT 1 CHECK > 0；product_id NOT NULL FK products(id)；user_id FK users(id)；session_id/user_id 皆可 NULL，沒有約束保證恰好一者存在或 owner/product 唯一。 |
| `orders` | `id TEXT`, `order_no TEXT`, `user_id TEXT`, `recipient_name TEXT`, `recipient_email TEXT`, `recipient_address TEXT`, `total_amount INTEGER`, `status TEXT`, `created_at TEXT` | id PK；order_no UNIQUE NOT NULL；user_id/收件欄位/total/status/created_at NOT NULL；status DEFAULT `pending` CHECK `pending/paid/failed`；user_id FK users(id)。 |
| `order_items` | `id TEXT`, `order_id TEXT`, `product_id TEXT`, `product_name TEXT`, `product_price INTEGER`, `quantity INTEGER` | id PK；order_id NOT NULL FK orders(id)；product_id/name/price/quantity NOT NULL；product_id 未設 FK；刪商品後歷史明細快照仍在。 |

金額以整數儲存，沒有貨幣欄位。訂單明細保存建立時的商品名稱與價格快照。`created_at`/`updated_at` 是 SQLite datetime 字串；只有商品更新會改 `updated_at`。

## 重要資料流與整合

### 購物車

前端 Auth 每次生成/重用 localStorage session id，API 同時可以攜帶 JWT。伺服器按 owner 欄位取購物車。加入商品會驗證 product 存在、quantity 轉成整數且至少 1，再檢查「既有 quantity + 新增 quantity」不超過庫存；同一 owner 的同商品累加為同一筆。修改數量與新增都不扣庫存，結帳建立訂單時才扣。

### 訂單建立與庫存

`POST /api/orders` 只讀登入 user 的購物車，先驗收件人三欄及 Email，再確認非空、逐商品檢查庫存並計算 `sum(price * quantity)`。之後一個 SQLite transaction 插入 orders、逐筆插入包含商品快照的 order_items、扣減 products.stock、刪除該使用者 cart_items。若 transaction 內 SQL 失敗會整體 rollback。庫存檢查發生於 transaction 外；SQLite 同步交易仍確保寫入區塊原子，但應留意未來改成非同步/多程序部署時的競態與校驗策略。

訂單編號格式 `ORD-YYYYMMDD-XXXXX`，尾碼是 UUID 前五碼大寫。建立訂單後狀態為 pending，且已扣庫存；付款失敗也不會退庫存。

### 付款/第三方

`PATCH /api/orders/:id/pay` 僅允許本人操作 pending 訂單，body `action: success|fail` 對應狀態 `paid|failed`。這是資料庫狀態模擬，沒有第三方 API、webhook、付款憑證或退款/取消流程。新增真實金流需重新設計付款建立/回調驗簽、冪等性、交易狀態與庫存補回，不可把目前 mock 當作已完成金流整合。

## 頁面路由與前端載入

| URL | EJS 內容 | layout / page script |
|---|---|---|
| `/` | `pages/index.ejs` | front / `index.js` |
| `/products/:id` | `pages/product-detail.ejs` | front / `product-detail.js` |
| `/cart` | `pages/cart.ejs` | front / `cart.js` |
| `/checkout` | `pages/checkout.ejs` | front / `checkout.js` |
| `/login` | `pages/login.ejs` | front / `login.js` |
| `/orders` | `pages/orders.ejs` | front / `orders.js` |
| `/orders/:id` | `pages/order-detail.ejs` | front / `order-detail.js` |
| `/admin/products` | `pages/admin/products.ejs` | admin / `admin-products.js` |
| `/admin/orders` | `pages/admin/orders.ejs` | admin / `admin-orders.js` |

`renderFront`/`renderAdmin` 先 render 頁面內容，再將 HTML body 注入 layout。`pageRoutes.js` 傳遞 `pageScript`、title、product/order id 等 locals；模板將部分 id 放進 `#app` data attribute，由頁面 JS 讀取。
