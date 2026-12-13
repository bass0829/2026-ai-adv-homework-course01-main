# 開發指南

## 開發原則

- 以目前 CommonJS + Express router + 同步 better-sqlite3 SQL 模式擴充，保持 API 回應 `{ data, error, message }` 一致。
- route 直接處理驗證/SQL/回應；跨端點認證等共用行為放在 middleware。避免把 JWT 或 admin 判斷只放在瀏覽器。
- SQL 使用 `db.prepare()` 綁定值參數。只有 SQL 欄位名稱/owner 欄位等不能用 bind 的片段應由程式內固定白名單選取，不能直接插入使用者輸入。
- 涉及多筆相依寫入（訂單、明細、庫存、清購物車）使用 `db.transaction()`。
- 商品刪除需考慮 order_items 歷史資料與 pending 訂單檢查；SQLite foreign keys 沒有 cascade 設定。
- 新功能先以 `docs/plans/` 留下 User Story、Spec、Tasks，完成時歸檔並同步功能及變更文件。

## 命名規則對照

| 範圍 | 現行規則 | 範例 |
|---|---|---|
| JavaScript 檔案 | lower camel words，以用途命名；測試檔以功能 + `.test.js` | `authMiddleware.js`, `orders.test.js` |
| Router | `<領域>Routes.js` | `productRoutes.js`, `adminOrderRoutes.js` |
| Middleware | `<用途>Middleware.js` | `authMiddleware.js` |
| 函式/區域變數 | camelCase | `generateOrderNo`, `totalAmount` |
| 常數 | 專案未全面採全大寫；一般常數採 camelCase，固定映射可採語意名稱 | `statusMap`, `actionMap` |
| DB 欄位 | snake_case | `created_at`, `product_id`, `total_amount` |
| API JSON | 依既有 API 保持欄位風格；user input 多為 camelCase，DB record 常為 snake_case | `recipientName`、`order_no` |
| URL | 小寫 kebab/複數資源名 | `/api/admin/products`, `/orders/:id` |
| EJS | `layouts/`, `pages/`, `partials/` 分層 | `views/pages/order-detail.ejs` |
| Vue 頁面腳本 | 對應頁面用途 kebab-case | `admin-products.js`, `product-detail.js` |
| CSS | Tailwind utility class；輸入/輸出固定 input.css/output.css | `public/css/input.css` |

## 模組系統

伺服器端 `package.json` 未設定 `type: module`，因此採 Node.js CommonJS：`require()` 與 `module.exports`。Vitest 設定檔使用 ESM `import`，由 Vitest/Vite 載入。瀏覽器端不是打包模組；layouts 依序載入 Vue global、auth、api、notification、header-init，再載入頁面腳本。頁面 JS 預期這些全域物件已存在。

## 新增或修改 API

1. 選擇適當 router，或在 `src/routes/<domain>Routes.js` 建立 Express router。
2. 需要登入/管理員權限時，掛 `authMiddleware`，管理功能再接 `adminMiddleware`；不要只依賴 EJS 頁面或 Vue guard。
3. 在 `app.js` 以明確 prefix 掛載 router。檢查順序，避免動態 `/:id` 路由與較具體路徑衝突。
4. 驗證 body/query/path 的型別與允許值，回傳適當 HTTP status 及 `{data:null,error,message}`。分頁要明確處理範圍。
5. SQL 使用 prepared statement。多筆變更需 transaction；新增資料時明確產 UUID。
6. 加入 `@openapi` JSDoc，標明 security、query/path、body required/optional、成功及錯誤 response。
7. 寫入對應 `tests/*.test.js`，需要新測試資料時使用 `tests/setup.js` 共用 helper 或在測試中自行準備。
8. 若有使用者可見功能，更新 `docs/FEATURES.md`、`docs/CHANGELOG.md`；必要時新增計畫文件。

## 新增 Middleware

1. 建立 `src/middleware/<purpose>Middleware.js`，以 `(req, res, next)` 形式實作。
2. 明確定義拒絕情況、status、error code 與 message；非同步錯誤需交給 `next(err)`（目前現有 middleware 多為同步）。
3. 在 `app.js` 全域掛載時考慮其與 body parser、session middleware、router 的先後；只對一組 route 生效則掛在該 router，減少非預期影響。
4. 記錄設定來源與 request property，並補上 middleware/API 測試。

## 新增資料表或欄位

目前 `src/database.js` 僅使用 `CREATE TABLE IF NOT EXISTS`，沒有版本化 migration。對既有使用者資料加欄位時，單純修改 CREATE TABLE 不會改變已存在的 table；需設計向前相容 migration（或明確的一次性遷移流程），避免直接要求刪除 DB。同步更新 schema 文件、查詢/寫入、約束與測試。

Foreign keys 已開啟。新增關聯前決定刪除策略；現有 schema 沒有 `ON DELETE CASCADE`。SQLite 使用同步 API，transaction callback 內不可等待非同步工作。

## 環境變數

| 變數 | 用途 | 必要性 | 預設值/行為 |
|---|---|---|---|
| `JWT_SECRET` | 簽發及驗證 JWT | 執行 server 必要；測試簽發 token 也實際需要 | 無。`server.js` 直接啟動時缺少會印 fatal 並 exit 1。 |
| `PORT` | HTTP listen port | 否 | `3001` |
| `FRONTEND_URL` | CORS 唯一允許 origin | 否 | `http://localhost:3001` |
| `ADMIN_EMAIL` | 初次 seed 管理員 email | 否 | `admin@hexschool.com` |
| `ADMIN_PASSWORD` | 初次 seed 管理員明文密碼（存 DB 前 bcrypt） | 否 | `12345678` |
| `NODE_ENV` | seed bcrypt rounds 的測試判斷 | 否 | 非 `test` 使用 10 rounds；`test` 使用 1 round |

`app.js` 會先執行 `dotenv.config()`，因此本機 `.env` 可供其後模組使用。沒有設定 `DATABASE_PATH`；DB 固定在 repo 根目錄。管理員 seed 只在指定 email 不存在時建立，環境值改變不會更新舊 seed。

## JSDoc / OpenAPI 格式

路由以 swagger-jsdoc 的 `@openapi` 區塊描述 endpoint。新增 endpoint 時沿用現有 YAML 風格：HTTP method、summary、tags、security、parameters/requestBody、responses。認證 endpoint 明列 `bearerAuth`；購物車標明 `bearerAuth` 與 `sessionId` 兩種選項。Body schema 標出 required 欄位及型別/限制，錯誤 response 描述實際情境。

範例：

```js
/**
 * @openapi
 * /api/example/{id}:
 *   get:
 *     summary: 取得範例資源
 *     tags: [Example]
 *     parameters:
 *       - in: path
 *         name: id
 *         required: true
 *         schema:
 *           type: string
 *     responses:
 *       200:
 *         description: 成功
 *       404:
 *         description: 資源不存在
 */
```

執行 `npm run openapi` 產生根目錄 `openapi.json`。它是生成物；修改來源應在 `swagger-config.js` 或 route JSDoc，不要只手改生成 JSON。

## 計畫歸檔流程

1. 計畫檔案命名格式：`YYYY-MM-DD-<feature-name>.md`
2. 計畫文件結構：User Story → Spec → Tasks
3. 功能完成後：移至 `docs/plans/archive/`
4. 更新 `docs/FEATURES.md` 和 `docs/CHANGELOG.md`

計畫放在 `docs/plans/`，完成的計畫放 `docs/plans/archive/`。目前目錄先保留為流程入口；提交計畫時需記錄範圍、API/資料變更、錯誤行為、驗收步驟及任務狀態。

## Git 與產生檔案

`public/css/output.css` 由 Tailwind CLI 產生；`openapi.json` 由 JSDoc 產生；`database.sqlite` 是執行時資料。修改來源後依需要重建產物，提交策略請依 repository 現有忽略設定確認（目前工作樹盤點未提供 `.gitignore` 內容，勿假定資料庫或輸出檔必然被忽略）。
