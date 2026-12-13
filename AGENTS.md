# AGENTS.md

## 專案概述

Flower Shop 是以 Node.js、Express 4、EJS、Vue 3（瀏覽器全域版）與 SQLite 建置的花卉電商示範專案。伺服器提供 EJS 頁面與 JSON REST API；使用者可瀏覽商品、以匿名工作階段或登入帳號操作購物車、建立訂單並模擬付款，管理員可維護商品及檢視訂單。

## 常用指令

| 指令 | 用途 |
|---|---|
| `npm install` | 安裝相依套件（含 better-sqlite3 原生模組） |
| `npm start` | 建置 Tailwind CSS 後啟動伺服器 |
| `npm run dev:server` | 直接啟動 Express（不建置 CSS） |
| `npm run dev:css` | 監看並建置 CSS |
| `npm run css:build` | 壓縮建置 CSS |
| `npm test` | 以 Vitest 順序執行 API 測試 |
| `npm run openapi` | 從 routes 的 JSDoc 產生 `openapi.json` |

## 關鍵規則

- API 成功與錯誤回應維持 `{ data, error, message }` 三欄格式；請參照既有狀態碼與錯誤代碼。
- 一般受保護 API 使用 `Authorization: Bearer <JWT>`；購物車才支援匿名 `X-Session-Id`。帶有無效 Bearer token 時，購物車不會退回 session 模式。
- 訂單建立以 `better-sqlite3` transaction 同步建立訂單明細、扣庫存並清空該使用者購物車；不要拆成彼此獨立寫入。
- `src/database.js` 在載入時建立 SQLite schema、WAL/foreign key 設定與種子帳號/商品；測試及伺服器共用此副作用。
- 功能開發使用 `docs/plans/` 記錄計畫；完成後移至 `docs/plans/archive/`，並更新 FEATURES 與 CHANGELOG。

## 詳細文件

- [./docs/README.md](./docs/README.md) — 專案介紹與快速開始
- [./docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) — 架構、目錄結構、API、資料庫與資料流
- [./docs/DEVELOPMENT.md](./docs/DEVELOPMENT.md) — 開發規範、命名、環境變數與計畫流程
- [./docs/FEATURES.md](./docs/FEATURES.md) — 功能行為、狀態與限制
- [./docs/TESTING.md](./docs/TESTING.md) — 測試規範與指南
- [./docs/CHANGELOG.md](./docs/CHANGELOG.md) — 更新日誌
