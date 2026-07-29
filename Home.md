# new_erp — 團購店 ERP

> **業態**：團購店（加盟店模式）/ **規模**：總倉 1 + 加盟店 100 + SKU 15,000
> **狀態**：**v0.2 schema 已部署到 Supabase dev**（~96 tables）— PRD / schema 階段完成、admin pilot UI 進行中
>
> **已上線**：會員 / 商品 / **訂單 key 單 MVP-0** ✅ / **採購端到端 (PR→PO→發送) ✅** / **撿貨累積 wave + 派貨 + 分店收貨 ✅** / **訂單明細物流 timeline + RPC 錯誤中文化** ✅ / **PR 兩種建單入口（A 針對團購 + B 全空白）** ✅（B 加列 UI 追 [#131](https://github.com/lt-foods/new_erp/issues/131)）/ **店間互動 Phase 5 — 訂單轉手 + 內部叫貨 + 總倉調度** ✅（[#132](https://github.com/lt-foods/new_erp/pull/132) [#133](https://github.com/lt-foods/new_erp/pull/133) [#134](https://github.com/lt-foods/new_erp/pull/134) [#135](https://github.com/lt-foods/new_erp/pull/135) merged、[#136](https://github.com/lt-foods/new_erp/pull/136) 為分店叫貨 mode open）/ **儲值金 Phase A+B — admin 寫入 + 訂單抵扣 + 取貨整合 + 列印** ✅（[#188](https://github.com/lt-foods/new_erp/pull/188) merged、[#190](https://github.com/lt-foods/new_erp/pull/190) open；Phase C/D 排在 [#191](https://github.com/lt-foods/new_erp/issues/191) [#192](https://github.com/lt-foods/new_erp/issues/192)）/ **Order status 中央化 + DB CHECK 鎖死 + 應收四捨五入到 1 元** ✅（隨 PR #190）/ **後台庫存總覽 `/inventory`（結存 + 流水 drill-down + 低庫存篩選）** ✅（2026-05-16）/ **退訂單回總倉 P1/P2 — 破損 movement 分流(damage) + 可退量含店端庫存上限 + 取貨後反悔自動 restock** ✅（2026-05-16）/ **補貨規則維護 `/inventory/reorder-rules`（upsert/delete RPC + admin RLS，順帶修復低庫存 filter）** ✅（2026-05-16）/ **盤點 `/inventory/stocktake`（draft→count→review→apply 產 gain/loss + 對齊 balance；5 RPC + RLS）** ✅（2026-05-16）

> **已 merge 進 main（2026-05-18，待 migration 套用至 prod 才生效）**：刪除商品（軟刪除→停產，守門：上架中／有訂單不可刪）PR [#278](https://github.com/lt-foods/new_erp/pull/278) merged；刪除開團（草稿限定實體刪除，cascade + append-only trigger 收放）PR [#279](https://github.com/lt-foods/new_erp/pull/279) merged。migration `20260618000010_rpc_delete_product` / `20260618000020_rpc_delete_campaign` 套用 prod 後升級進「已上線 ✅」。

> **開團「重新同步商品/價格」按鈕（2026-05-20）**：`rpc_resync_campaign_from_product`（名稱/價格←product、補 active SKU、回填 `status=pending` 待確認訂單，守門：draft/open 限定、active SKU 缺零售價拒跑不寫 0、dry-run 預覽）。**#299 已 merge**（功能本體，HQ 權限，migration `20260620000010`）；**權限收緊成僅管理員 owner/admin + `CampaignForm` 儲存鈕 gate 由 [#303](https://github.com/lt-foods/new_erp/pull/303) 補**（squash 漏，migration `20260620000020`，prod 以此為準）。issue [#300](https://github.com/lt-foods/new_erp/issues/300)。

> **已 merge 待部署**：員工管理頁「新增員工」（Edge Function `staff-create` + 一次性臨時密碼，解除 staff v1「不做邀請新員工」）PR [#286](https://github.com/lt-foods/new_erp/pull/286) **merged**；**修復** [#288](https://github.com/lt-foods/new_erp/pull/288)（config.toml `verify_jwt=false`，否則瀏覽器 CORS preflight 被擋報 "Failed to send a request to the Edge Function"）。merge #288 後 `supabase functions deploy staff-create` 重新部署才生效（無 migration / 無新 secret）。詳見 [員工權限模組](員工權限模組)。

> **開發中 / 待 merge+套用 migration**：開團列表頁多選後「批次設定收單時間」（新 RPC `rpc_bulk_set_campaign_end_at`，同 tenant、僅 draft/open 可改、回傳變更筆數）PR [#287](https://github.com/lt-foods/new_erp/pull/287) open；merge 後貼 migration `20260618000040` 到 prod 才生效（無新表/enum）。

> **出貨價格防呆（2026-06-11，楊小胖回報）**：成本/分店價未設定不能出倉 — 3 支出倉 RPC 守衛（wave 派貨/補貨直派/待派發批次，僅 hq_to_store）＋ `rpc_outbound` avg_cost=0 改以現行成本價計費（月結不再 0 元）＋ 派貨工作台缺價 pill 可直接補價。PR [#435](https://github.com/lt-foods/new_erp/pull/435) open、migration `20260705000000` **待套 prod（部署前先跑覆蓋率探測，見 PR 描述）**。詳見 [庫存模組](庫存模組)。

> **配送日改在總倉收件匣設定（2026-07-29）**：派貨工作台 `/wms/picking` 移除「配送日」選擇器，建撿貨單一律預設隔天；改到 `/hq/inbox?source=picking` 撿貨單 row 的「📅 配送日」chip 或 PickModal 標頭點日期即改（呼叫既有 `rpc_update_wave_date`，shipped/cancelled 唯讀）。無新 migration。PR [#554](https://github.com/lt-foods/new_erp/pull/554)；**批次設定配送日**（勾選多張一次改同一天）PR [#555](https://github.com/lt-foods/new_erp/pull/555)（疊在 #554 上，先 merge #554）。詳見 [庫存模組](庫存模組)。

---

## 快速導覽

### 📦 模組文件（v0.1 + v0.2 addendum）

| 模組 | 總覽 | PRD v0.1 | v0.2 Addendum | DB / Schema |
|---|---|---|---|---|
| **商品** | [商品模組](商品模組) | [PRD](PRD-商品模組) | — | [DB](DB-商品模組) |
| **會員** | [會員模組](會員模組) | [PRD](PRD-會員模組) | — | [DB](DB-會員模組) |
| **庫存** | [庫存模組](庫存模組) | [PRD](PRD-庫存模組) | [v0.2 addendum](https://github.com/www161616/new_erp/blob/main/docs/PRD-庫存模組-v0.2-addendum.md) ✅ | [DB](DB-庫存模組) |
| **採購** | [採購模組](採購模組) | [PRD](PRD-採購模組) | [v0.2 addendum](https://github.com/www161616/new_erp/blob/main/docs/PRD-採購模組-v0.2-addendum.md) ✅ | [DB](DB-進貨模組) |
| **銷售** | [銷售模組](銷售模組) | [PRD](PRD-銷售模組) | — | [DB](DB-銷售模組) |
| **訂單取貨** | [訂單取貨模組](訂單取貨模組) | [PRD](PRD-訂單取貨模組) | [v0.2 addendum](https://github.com/www161616/new_erp/blob/main/docs/PRD-訂單取貨模組-v0.2-addendum.md) ✅ | [schema SQL](https://github.com/www161616/new_erp/blob/main/supabase/migrations/20260423120000_stores_order_schema.sql) |
| **通知** | [通知模組](通知模組) | [PRD](PRD-通知模組) | — | — |
| **應付帳款 / 零用金** | [應付帳款 / 零用金](應付帳款模組) | — | [PRD v0.2（新 module）](https://github.com/www161616/new_erp/blob/main/docs/PRD-應付帳款零用金-v0.2.md) ✅ | — |
| **供應商整合** | [供應商整合](供應商整合模組) | — | [PRD v0.2（新 module）](https://github.com/www161616/new_erp/blob/main/docs/PRD-供應商整合-v0.2.md) ✅ | — |
| **LIFF 前端** | [LIFF 前端](LIFF前端) | [PRD](PRD-LIFF前端) | — | — |
| **員工權限** | [員工權限模組](員工權限模組) | — | — | [staff_permissions SQL](https://github.com/lt-foods/new_erp/blob/main/supabase/migrations/20260613000150_staff_permissions.sql) |
| **條碼** | — | [PRD](PRD-條碼模組)（併入商品）| — | — |

### 🎯 v0.2 里程碑（2026-04-22 landed）

- ✅ **lt-erp feature audit 完成** — 確認 UX 對齊原則（資料層 new_erp / UX 層 lt-erp）
- ✅ **5 份 v0.2 PRD addendum 完成**（訂單取貨 / 庫存 / 採購 + 供應商整合 / 應付帳款零用金 兩個新 module）
- ✅ **Q1-Q5 scope decisions** — [決策 SSOT](https://github.com/www161616/new_erp/blob/main/docs/decisions/2026-04-22-v0.2-scope-decisions.md)
- ✅ **6 migrations 推 Supabase dev**（+40 tables：picking_waves 3 / demand-aid-settlement 7 / purchase-review-arrival 2 + ALTER / xiaolan 6 / ap-petty-expense 8 + v0.1.1 backfill 12）
- ⏳ **PR [#100](https://github.com/www161616/new_erp/pull/100)** merge 後 staging 同步

---

## 模組依賴圖

```mermaid
graph TD
    subgraph 主檔層
      P[商品模組<br/>Product]
      M[會員模組<br/>Member]
    end

    subgraph 核心層
      I[庫存模組<br/>Inventory<br/>SSOT]
    end

    subgraph 業務層
      PO[採購模組<br/>Purchase]
      S[銷售模組<br/>Sales / POS]
    end

    subgraph 前端 / 整合
      L[LIFF 前端<br/>另案]
      N[通知模組<br/>待建]
      O[訂單模組<br/>待建]
    end

    P -->|SKU / 條碼 / 價格| I
    P -->|SKU / 供應商關聯| PO
    P -->|SKU / 當前售價 / 促銷| S
    M -->|會員等級倍率 / 折扣| S
    M -->|會員識別 QR| S
    PO -->|收貨 rpc_inbound| I
    S -->|結帳 rpc_outbound / 退貨 rpc_inbound| I
    O -->|reserve 庫存| I
    O -->|觸發採購需求| PO
    O -->|顧客下單 → 取貨| S
    M --> N
    S --> N
    O --> N
    L --> M
    L --> N
    L --> O

    style P fill:#fff3cd
    style M fill:#fff3cd
    style I fill:#d1ecf1
    style PO fill:#d4edda
    style S fill:#d4edda
    style N fill:#f8d7da,stroke-dasharray: 5 5
    style L fill:#f8d7da,stroke-dasharray: 5 5
    style O fill:#f8d7da,stroke-dasharray: 5 5
```

**分層原則**：
- 🟡 **主檔層**：其他模組的 FK 根基
- 🔵 **核心層**：庫存數字 SSOT
- 🟢 **業務層**：所有庫存變動皆呼叫核心層 RPC
- 🔴 **待建立**：虛線框為 P0+ 外掛模組

---

## 業態背景（團購店核心流程）

```
1. 總倉小幫手上架新商品、建主檔
2. 發到 LINE 社群記事本 + 各門市專屬頻道（20 個）
3. 顧客在自己門市頻道留言「+N」下訂（可多品、可改單）
4. 結單 → 小幫手統計（v1 人工登打 / P1 Claude vision 解析截圖）
5. 向供應商開 PO（LINE / Email / 電話混合）→ 到貨總倉
6. 總倉配送到各門市
7. 推播顧客取貨 → 門市取貨結算（自建 POS）
```

### 關鍵業務決策

- 前端載體：**LINE 官方帳號 + LIFF**，不做原生 APP
- 顧客需雙加：LINE 社群（看團購）+ LINE OA（收通知）
- POS：**自建**（不買現成）、v1 只收現金、先不開發票
- 稅制：5% 含稅價、無免稅品
- 會員：手機號 + LIFF 動態 QR 雙主；點數次年底到期、儲值金不退現
- 庫存：移動平均成本、**FEFO**（先到期先出）+ 分類寬限天數
- 店長寬鬆權限：可改本店價、可互調、可緊急 PO，事後稽核

---

## 開發現況

- **設計文件**：[docs/](https://github.com/www161616/new_erp/tree/main/docs) — v0.1 PRD × 8 + v0.2 addendum × 3 + 新 module PRD × 2
- **Migrations**：[supabase/migrations/](https://github.com/www161616/new_erp/tree/main/supabase/migrations) 6 份（initial 56 tables + v0.2 +40 tables）
- **決策 SSOT**：[docs/decisions/](https://github.com/www161616/new_erp/tree/main/docs/decisions)
- **Issues**：[open](https://github.com/www161616/new_erp/issues)
- **技術棧**：PostgreSQL 15+ / Supabase（auto-gen + RPC + RLS + Edge Functions）+ Next.js / Tailwind / shadcn-ui（前端待 scaffold）

---

## 下一步（2026-04-22 晚間更新）

1. **Merge PR [#100](https://github.com/www161616/new_erp/pull/100)** — v0.2 migrations 正式進 main
2. **Phase 1 mockup**（pilot 必備 UX）— 開團總表 matrix / 揀貨波次 / 分店首頁
3. **Seed `expense_categories`**（PRD #5 §10 留 placeholder、待會計師確認科目清單）
4. **25 題 v0.2 open questions 批次清**（散在 5 份 addendum 的 §8 / §10）
5. Pilot 門市選定（[#37](https://github.com/www161616/new_erp/issues/37)）
