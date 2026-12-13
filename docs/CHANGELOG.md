# 更新日誌

本專案目前沒有可供文件整理的既有 release/tag 歷史；以下記錄本次建立文件時，從目前原始碼盤點出的功能基線。後續依日期追加已完成變更，避免將計畫中的工作記為已交付。

## [Unreleased]

### 文件

- 新增 `AGENTS.md` 專案入口、常用指令、關鍵協作規則及詳細文件索引。
- 新增 README、架構、開發、功能、測試及變更日誌文件。
- 建立 `docs/plans/` 與 `docs/plans/archive/` 計畫目錄。

### 目前程式功能基線（盤點記錄）

- Express/EJS 花卉電商，包含商品瀏覽、註冊登入、購物車、訂單、模擬付款與管理頁面。
- better-sqlite3 建立 users、products、cart_items、orders、order_items schema 並 seed 管理員及商品。
- API 提供 JWT 認證、admin 授權及 cart Bearer/session 雙模式。
- Vitest/Supertest 測試 auth、products、cart、orders、admin products/orders API。

## 歷史格式

後續版本以日期或版本標題分組，記錄使用者可感知變更、API/schema 不相容變更、修正與文件更新。沒有實際完成的內容不列入 changelog。
