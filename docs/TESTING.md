# 測試指南

## 測試工具與執行

使用 Vitest 2 作測試執行器、Supertest 對匯出的 Express app 發 HTTP 請求。設定 `globals: true`，測試可直接使用 `describe/it/expect`。`fileParallelism: false`，並明列檔案順序，以降低共享 SQLite 資料造成的互相干擾。

```sh
npm test
```

目前 config 的順序：

1. `tests/auth.test.js` 建帳號、登入、測 profile。
2. `tests/products.test.js` 讀取商品及分頁。
3. `tests/cart.test.js` 測匿名與登入購物車。
4. `tests/orders.test.js` 建立訂單、清空購物車及查詢。
5. `tests/adminProducts.test.js` 管理商品 CRUD 與權限。
6. `tests/adminOrders.test.js` 建立測試訂單後查管理列表及詳情。

各檔案內測試預設依宣告順序執行，若調整 sequence，須檢查對共享 DB 的依賴。

## 測試檔案

| 檔案 | 覆蓋內容 | 重要前置/狀態 |
|---|---|---|
| `tests/setup.js` | 匯出 app、Supertest request、管理員登入與使用者註冊 helper | import app 會載入並初始化真實 `database.sqlite`。 |
| `tests/auth.test.js` | 註冊成功、email 重複、管理員登入、錯誤密碼、profile 成功/缺 token | 使用 email timestamp 避免重複註冊衝突。 |
| `tests/products.test.js` | 列表、分頁、詳情、不存在商品 404 | 假設 seed products 存在。 |
| `tests/cart.test.js` | guest add/get/update/delete、會員 add、不存在商品 | 共用一個 session id；選 seed 商品。 |
| `tests/orders.test.js` | 登入者由 cart 建單、空 cart、無 auth、列表、詳情、404 | 測試順序依賴：建立訂單會清 cart，下一例驗空購物車。 |
| `tests/adminProducts.test.js` | admin list/create/partial update/delete、一般 user 403、無 token 401 | 刪除自行建立商品；管理員 token 由固定 seed credential 取得。 |
| `tests/adminOrders.test.js` | 建立 order、admin list/status filter/detail、一般 user 403 | `beforeAll` 先註冊會員、加商品並建立 pending 訂單。 |

## 共用輔助函式

`tests/setup.js` 的 `getAdminToken()` 使用 `admin@hexschool.com` / `12345678` 登入 seed 管理員，回傳 token；若用不同 `ADMIN_EMAIL`/`ADMIN_PASSWORD` 跑測試，helper 目前不會跟著環境變數變更。`registerUser(overrides)` 接受可選 `email/password/name`，預設 email 含 timestamp/random suffix、密碼 `password123`、名稱「測試使用者」，回 `{ token, user }`。`request` 是 Supertest instance，可直接 `.get/.post/.set/.send`。

## 新增測試步驟

1. 在對應 `tests/<domain>.test.js` 增加行為案例；若是新領域新增測試檔。
2. 認證情境使用 `registerUser()` 或 `getAdminToken()`，並在 request 上設定 `Authorization: Bearer ${token}`；匿名購物車設定 `X-Session-Id`。
3. 測試正常、驗證失敗、資源不存在、權限及 owner 隔離等重要分支；涉及 transaction 時可確認失敗後資料沒有部分寫入。
4. 測試具有先後狀態依賴時，在同一測試或 `beforeAll` 準備完整狀態，避免依賴其他檔案偶然留下的資料。
5. 新檔案若需固定執行位置，加入 `vitest.config.js` `sequence.files`，並記錄理由。
6. 執行 `npm test`。本文件只說明既有測試方式；是否執行由工作需求決定。

範例：

```js
const { app, request, registerUser } = require('./setup');

describe('Example API', () => {
  it('returns an authenticated resource', async () => {
    const { token } = await registerUser();
    const res = await request(app)
      .get('/api/example')
      .set('Authorization', `Bearer ${token}`);

    expect(res.status).toBe(200);
    expect(res.body).toMatchObject({ error: null });
  });
});
```

## 常見陷阱與涵蓋限制

- 測試連到 repo 根目錄 `database.sqlite`，不是臨時 DB；資料會跨次執行留存。不要拿含重要資料的本機 DB 跑測試。
- `src/database.js` 在 import 時立即 seed。管理員 seed email 已存在時不會重設密碼；若本機 DB 的 admin 密碼不同，`getAdminToken()` 會失敗。
- `NODE_ENV=test` 只將初始管理員 bcrypt rounds 降為 1，並沒有隔離資料庫。若管理員已先以非 test 啟動建立，該 hash 不會重建。
- 順序依賴明確存在於 `orders.test.js`：首例建單清空購物車，下一例才驗空 cart。改為平行執行會造成競態；目前 Vitest 關閉 file parallelism。
- admin product 測試新增再刪除商品；失敗中斷時可能留下測試商品。
- 部分重要分支目前沒有測試：無效/過期 JWT、無效 Bearer + 有效 session、購物車累加/超庫存、owner 隔離、空 cart/庫存不足 rollback、付款 success/fail/重複付款、pending product deletion 409、admin orders pagination/無效 status 等。新增功能時補測，不要把未測行為當成已驗證。
- 沒有 E2E/browser 測試、視覺測試或外部支付整合測試；現有 tests 主要確認 API response 與部分資料流程。
- `apiFetch` 遇到任何 401 會清 token 並導登入；目前 Supertest 不測瀏覽器 localStorage、Vue lifecycle、頁面渲染或 CDN 可用性。
