# LIFF 前端（顧客端網頁）

> **定位**：顧客端在 LINE 內開啟的網頁應用、取代原生 APP（P2+ 前）
> **狀態**：PRD v0.1 完成、Open Questions **14/14 ✅**

## 📄 詳細文件

- **[PRD-LIFF前端](PRD-LIFF前端)** — 完整規格

## 核心架構

**加盟店模式設計**：同一個 LIFF channel 被 100+ 家加盟店 OA 共用、用 URL query 區分 store

```
顧客加 A 店 OA → OA 推 LIFF 連結
  ↓ https://liff.line.me/{LIFF_ID}?store=a_store_id
LIFF 網頁取 line_user_id + URL 的 store_id
  ↓ POST /liff-session Edge Function
後端驗 ID Token + 查 member_line_bindings → 發 Supabase JWT
  ↓ LIFF 帶 JWT 呼叫 Supabase API
RLS 隔離：顧客只看自己 × 該店資料
```

## v1 功能

- 🆔 **會員 QR** — 動態 60 秒刷新、HMAC 簽章（店員 POS 掃）
- 💰 **餘額** — 點數 + 儲值金即時顯示（該店獨立帳戶）
- 📦 **訂單查詢** — 進行中 + 歷史 3 個月
- 🔗 **社群暱稱綁定** — 自助寫入 `customer_line_aliases`
- 👤 **個人資料** — 改姓名 / Email / 生日（手機不可改）
- 📜 **流水** — 點數 / 儲值金歷史
- 📮 **GDPR 刪除請求** — 提交、總部手動處理

## v1 **不做**

- ❌ 下單（仍走 LINE 社群 `+N`；P2+ 原生 APP 再談）
- ❌ 儲值金加值 / 點數折抵操作（門市端處理）
- ❌ 促銷 / 行銷頁
- ❌ 即時客服
- ❌ 商品目錄瀏覽
- ❌ 多語系

## 核心整合點

```mermaid
graph LR
    C[顧客 LINE] -->|LIFF| L[LIFF 網頁]
    L -->|ID Token| E[Edge Function<br/>liff-session]
    E -->|Supabase JWT| L
    L -->|RPC / REST| S[Supabase]
    S --> M[會員模組<br/>member_line_bindings]
    S --> O[訂單模組<br/>customer_orders]
    S --> P[商品模組<br/>prices / SKU]
    S --> N[通知模組<br/>notification_logs]
```

## 關鍵技術決策

- **框架**：Next.js 14+ / React 18 / Tailwind / shadcn-ui
- **LIFF SDK**：`@line/liff` 官方
- **QR**：`qrcode` npm
- **獨立 repo**：`new_erp_liff`（跟 ERP 主庫分離）
- **部署**：Vercel / Netlify
- **認證**：LIFF ID Token → Edge Function 驗 → Supabase JWT

## 吸收的決策（跨模組）

- 加盟店模式（LIFF 共用 + URL store_id）
- 會員分店獨立（`member_id` 不同店不同）
- 動態 QR 60s + HMAC（會員 Q3/Q11）
- 不做下單 v1（訂單模組 Non-Goals）
- GDPR 手動處理（會員 Q13）
- **P2+ 原生 APP** 推出時、LIFF 保留 vs 停用待議

## 關鍵決策摘要（14/14 ✅）

| 題 | 決定 |
|---|---|
| Q1 LIFF 申請方 | **總部一次申請、全店共用**（URL 帶 store_id）|
| Q2 手機 OTP | v1 不做、P1 再加 |
| Q3 Session 機制 | **Supabase Auth cookie + JWT**（RLS 原生整合）|
| Q4 LIFF size | full（全螢幕）|
| Q5 新會員欄位 | 手機 + 姓氏 + 生日（3 欄最小必要）|
| Q6 忘記手機 | 不可自助、需到門市 |
| Q7 主畫面訂單筆數 | 3 筆 + 看更多連結 |
| Q8 歷史訂單 UI 保留 | **6 個月**（底層 7 年）|
| Q9 LIFF URL 欄位 | `tenant_settings.liff_url` 單一值 |
| Q10 HMAC secret | **Supabase Vault**（v1 直接上）|
| Q11 社群 channel | 新增 `locations.line_community_channel_id` 單值 |
| Q12 LIFF 下單 | 架構預留、v1 不做（P2+ 跟 APP 同步）|
| Q13 多語系 | v1 中文、P1 評估 |
| Q14 APP 推出後 LIFF | **雙軌保留**（顧客可選擇）|

## 關聯 Issues

- [#19 建立 LIFF 前端規格 PRD](https://github.com/www161616/new_erp/issues/19)
- [#22 LIFF QR HMAC 驗證 Spike](https://github.com/www161616/new_erp/issues/22)
- [所有 module:liff issues](https://github.com/www161616/new_erp/issues?q=is%3Aissue+label%3Amodule%3Aliff)

---

**↩ 回到 [首頁](Home)**
