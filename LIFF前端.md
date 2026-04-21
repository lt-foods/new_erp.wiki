# LIFF 前端（另案）

> **狀態**：🚧 **待建立 PRD** — 另案開發
> **優先序**：P1（Phase 3 訂單流程完整時做）

## 定位

**LIFF = LINE Front-end Framework**：在 LINE 內開啟的網頁應用（透過 LINE 官方帳號進入）。

顧客端功能集中地，取代原生 APP：

## 功能範圍

### 會員中心
- 會員卡**動態 QR**（60s 刷新、HMAC 簽章）
- 點數 / 儲值金餘額 + 流水
- 會員等級 + 升等進度
- 個人資料維護（手機 / 姓名 / 生日）

### 訂單查詢
- 我的團購訂單清單
- 訂單詳情 + 取貨資訊
- 取貨完成確認（掃 QR）

### 社群暱稱綁定
- 首次進 LIFF → 綁定社群暱稱 ↔ 會員
- 後續系統自動對應「涂003886」→ member_id 123

### 推播接收
- LINE OA 推播：取貨通知、點數到期、生日祝賀
- LIFF 內 in-app notification

## 技術架構

```mermaid
graph LR
    U[顧客手機 LINE] -->|掃 OA QR / 點連結| LIFF[LIFF 網頁]
    LIFF -->|Supabase client| API[Supabase API]
    API -->|RLS / RPC| DB[Postgres]
    OA[LINE OA] -->|Messaging API| U
    EF[Edge Function] -->|webhook| OA
```

## 開發獨立性

- **另案 repo**：建議獨立開發、獨立部署（例：`new_erp_liff` repo）
- **技術選型**：Next.js / React + LIFF SDK + Supabase client
- **認證**：LIFF `ID Token` → 換取 Supabase session（可能走 Edge Function 中介）

## 關聯 Issues

- [#19 建立 LIFF 前端 PRD](https://github.com/www161616/new_erp/issues/19)
- [#22 LIFF QR HMAC 驗證 spike](https://github.com/www161616/new_erp/issues/22)
- [所有 module:liff issues](https://github.com/www161616/new_erp/issues?q=is%3Aissue+label%3Amodule%3Aliff)

---

**↩ 回到 [首頁](Home)**
