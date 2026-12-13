# 功能清單與行為

此文件依目前 routes、middleware、前端頁面與 API tests 記錄。狀態「已實作」代表程式碼存在，不代表具備生產級完整性；測試範圍以 TESTING.md 為準。

## 功能狀態

| 功能 | 狀態 | 主要入口 |
|---|---|---|
| 商品瀏覽、分頁、詳情 | 已實作 | `GET /api/products`、`GET /api/products/:id`、首頁/商品頁 |
| 註冊、登入、個人資料 | 已實作 | `/api/auth`、`login.js` |
| 匿名及會員購物車 | 已實作 | `/api/cart`、`cart.js` |
| 結帳建立訂單與扣庫存 | 已實作 | `POST /api/orders`、`checkout.js` |
| 訂單列表/詳情 | 已實作 | `/api/orders`、`orders.js` |
| 模擬付款狀態 | 已實作（mock） | `PATCH /api/orders/:id/pay` |
| 後台商品 CRUD | 已實作 | `/api/admin/products`、`admin-products.js` |
| 後台訂單檢視 | 已實作 | `/api/admin/orders`、`admin-orders.js` |
| 真實第三方支付 | 未實作 | 無 provider/webhook |
| 登入時合併匿名購物車 | 未實作 | 無 merge endpoint/流程 |
| 使用者管理、改密碼、登出 API | 未實作 | 僅前端清除 localStorage |

## 商品瀏覽

`GET /api/products?page=&limit=` 公開取得商品，`page` 以 `parseInt` 讀取後最低為 1，預設 1；`limit` 預設 10 並限制 1–100。結果依 `created_at DESC` 排序，回傳 `data.products` 及 `{total,page,limit,totalPages}`。首頁 Vue 固定請求 `limit=9`，翻頁沿同一 API 載入。詳情 `GET /api/products/:id` 回完整商品 row；不存在為 404 `NOT_FOUND`。產品管理刪除後 public detail 查不到。

## 帳號與認證

### 註冊 `POST /api/auth/register`

必填 body `email`、`password`、`name`。Email 用簡單 regex 驗證；密碼最少 6 字元；email 唯一。密碼以 bcrypt 10 rounds 雜湊，角色固定 `user`，成功回 201，包含安全 user 欄位及 7 天 JWT。缺欄位、格式錯誤、密碼過短回 400 `VALIDATION_ERROR`；重複 email 回 409 `CONFLICT`。輸入不會 trim/lowercase，email 比對採 SQLite 的實際比較規則。

### 登入 `POST /api/auth/login`

必填 email/password。先依 email 查 users，再 bcrypt compare；帳號不存在及密碼錯誤都回 401 `UNAUTHORIZED`，避免錯誤訊息區分。成功回 user 與 7 天 token。缺欄位回 400。JWT 使用 `jsonwebtoken` 預設簽署算法（驗證端限定 HS256），payload 為 userId/email/role。

### 個人資料 `GET /api/auth/profile`

要求 Bearer JWT；查詢 DB 後回 id/email/name/role/created_at。auth middleware 已先確認 user 存在，因此 route 的 404 分支是防禦性檢查。無 token/無效/過期/user 已刪除回 401。

前端把 token、user 放在 localStorage。`Auth.logout()` 只清除 token/user 並導首頁，不會撤銷 JWT；session id 保留。`Auth.requireAuth()`/`requireAdmin()` 控制頁面導向，伺服器 API 仍獨立授權。

## 購物車

購物車是唯一支援匿名身份的 API。每個請求可帶 `Authorization: Bearer ...` 或 `X-Session-Id`；有效 JWT 優先歸屬 user，沒有 Bearer 才依 session id。若有無效 Bearer，立即 401，即使 session id 有效亦然。匿名 session id 僅由 client 提供，伺服器不簽發或驗證。

### `GET /api/cart`

無 query/body。依 owner 取項目，join 商品欄位，回 `data.items[]`（項目 id、product_id、quantity、巢狀 product name/price/stock/image_url）與 `data.total`（現價乘數量總和）。已刪除商品按目前 FK 不應存在對應 cart item。

### `POST /api/cart`

必填 `productId`；`quantity` 選填，預設 1。程式用 `parseInt` 轉換並要求至少 1（例如部分數字字串可能被 parseInt 接受）。商品不存在 404 `NOT_FOUND`；數量不合法 400 `VALIDATION_ERROR`；需求超過現存 stock 400 `STOCK_INSUFFICIENT`。若 owner 已有該商品，數量累加並沿用 item id；否則建立 UUID 新 row。購物車只做庫存檢查，不預扣庫存。

### `PATCH /api/cart/:itemId`

必填 `quantity`，parseInt 後需 >=1。項目必須屬於目前 owner，否則 404 `NOT_FOUND`。超過商品現有庫存回 400 `STOCK_INSUFFICIENT`；成功覆寫數量並回 item 欄位。API 不允許以 0 刪除，需呼叫 DELETE。

### `DELETE /api/cart/:itemId`

只刪除屬於 owner 的項目。不存在或非本人項目同樣回 404，成功回 `data:null`。匿名與會員購物車彼此隔離；登入後沒有自動合併。

前台首頁/詳情加入時固定顯示通知，導覽 badge 計算的是項目數而非商品總件數；首頁與詳情的 badge 會每次加 1，即使累加 quantity 大於 1。

## 結帳及訂單

訂單 API router 全部需 JWT。`POST /api/orders` body 必填 `recipientName`、`recipientEmail`、`recipientAddress`；三者以 truthy 檢查，email 用簡單 regex。格式不正確/缺欄位回 400 `VALIDATION_ERROR`。登入使用者購物車空回 400 `CART_EMPTY`；任一商品數量高於 stock 回 400 `STOCK_INSUFFICIENT` 並列出商品名。

總價依建立時商品 price × quantity 計算。交易內寫入 `orders`（初始 pending）、每項 `order_items` 快照、扣除各商品庫存、清空會員購物車；成功 201 回訂單 id、order_no、total_amount、status、items、created_at。guest cart 不會被用於訂單，因為此 endpoint 只查 `user_id`。訂單建立後庫存已扣，付款結果不改庫存。

`GET /api/orders` 無參數，僅列出登入者自己的訂單，依 created_at DESC。`GET /api/orders/:id` 僅能取本人訂單；不存在與他人訂單均回 404 `NOT_FOUND`，避免洩露存在性。詳情含收件資料及 items 快照。

### 模擬付款 `PATCH /api/orders/:id/pay`

Body 必填 `action`，允許 `success`、`fail`；對應狀態 `paid`、`failed`。僅本人訂單可修改；不存在/非本人回 404；狀態不是 pending 回 400 `INVALID_STATUS`；無效 action 回 400 `VALIDATION_ERROR`。成功回更新後訂單和明細。沒有外部金流、退款、取消、webhook 或失敗退庫存機制。

## 管理員商品管理

所有 `/api/admin/products` 端點先驗 Bearer，再要求 JWT payload role 為 admin。列表 query `page` 預設 1 並最低 1；`limit` 預設 10、範圍 1–100，依建立時間新到舊。

`POST /` 必填 `name`、正整數 `price`、非負整數 `stock`；`description`/`image_url` 選填，空值轉 NULL。成功 201。`PUT /:id` 為部分更新：所有欄位選填，未提供保留舊值；name 若提供不可 trim 後為空，price/stock 經整數及範圍驗證，更新 `updated_at`。description/image_url 可設為空字串（不會自動轉 NULL）。商品不存在 404。需注意若 name 不是字串，`.trim()` 可能拋例外而交由 error handler 處理。

`DELETE /:id` 先確認商品存在；若任何 pending 訂單明細引用它，回 409 `CONFLICT`；否則刪除，回 `data:null`。 paid/failed 訂單不阻止刪除，因 order_items 的 product_id 沒有 FK，歷史快照保留。若購物車仍引用，foreign key 可能使刪除 SQL 失敗；程式沒有先清購物車或將該錯誤轉成明確 conflict。

## 管理員訂單

所有 `/api/admin/orders` 端點需要 JWT + admin。`GET /` 支援 `page`（預設 1，最低 1）、`limit`（預設 10，限制 1–100）及 `status`。status 僅對 `pending|paid|failed` 套用篩選；其他值忽略。列表含訂單欄位及 pagination，依 created_at DESC。

`GET /:id` 回完整訂單、order_items 與 user name/email；找不到回 404 `NOT_FOUND`。目前沒有管理員修改訂單狀態或付款、取消訂單端點。

## Web 頁面

頁面路由由 `src/routes/pageRoutes.js` 提供：首頁、商品詳情、購物車、結帳、登入、我的訂單、訂單詳情、後台商品及訂單。內容模板配對 front/admin layout；Vue 頁面腳本負責呼叫 API。結帳、訂單頁由前端檢查登入，後台頁面由 `Auth.requireAdmin()` 控制瀏覽器導向；伺服器 API 的認證才是授權邊界。404 API 回 JSON；其他 404 render 前台 404。

## 尚未涵蓋的產品行為

- 沒有商品搜尋、分類、排序 query、優惠券、運費、稅金、貨幣設定或多地址簿。
- 沒有登入/註冊 rate limit、密碼重設、email 驗證、refresh/revoke token。
- 沒有匿名購物車遷移至會員帳號。
- 沒有真實金流、webhook、退款與付款失敗庫存補回。
- 沒有 DB migration 管理、cascade delete、排程清理或庫存預留/保留期限。
