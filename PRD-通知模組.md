---
title: PRD - 通知模組
module: Notification
status: draft-v0.1
owner: www161616
created: 2026-04-21
tags: [PRD, ERP, 通知, Notification, LINE, OA]
---

# PRD — 通知模組（Notification Module）

> 零售連鎖 ERP，總倉 1 + 門市 100 + SKU 15,000。
> 本模組負責「何時、對誰、透過什麼管道、發什麼訊息」，以及「送達 / 失敗 / 重試」的稽核。
> v0.1 checklist 版。

---

## 1. 模組定位
- [x] **事件驅動**：其他模組（訂單 / 庫存 / 採購）發事件，本模組消費
- [x] 統一 **訊息發送管道**：v1 只接 LINE（顧客走 OA、店長走群組）；簡訊 / Email 未來再開
- [x] 統一 **訊息範本 / 變數代入**（總部預設、店長可微調）
- [x] **失敗不擋業務主流程**：送不到只記錄、不 rollback 上游（例如訂單仍算成立）
- [x] **不承擔會員生命週期通知**（生日 / 升等 / 點數到期 / 儲值金餘額）— v1 明確排除
- [x] 其他模組 **不得直接呼叫 LINE API**，一律透過本模組 RPC（`rpc_enqueue_notification`）

---

## 2. 核心概念 / 名詞定義
- [x] **通知事件（Event）**：由上游模組產生的訊號，如「訂單到貨」「快過期」
- [x] **通知類型（Notification Type）**：對應的通知種類 code，如 `pickup_ready` / `pickup_reminder` / `pickup_overdue`
- [x] **範本（Template）**：特定通知類型的訊息格式（含變數 placeholder），總部出預設、店長可覆寫
- [x] **通知記錄（Notification Log）**：每一則實際發出的通知，狀態 = `queued / queued_deferred / sent / failed / blocked`
- [x] **收件人（Recipient）**：顧客（`line_user_id`）或店長群組（`line_group_id`）
- [x] **時段規則（Quiet Hours）**：僅允許發送的時間窗（顧客 09:00–21:00；店長全天）
- [x] **失敗清單（Failure List）**：`status = failed / blocked` 的後台清單，供店長人工跟進

---

## 3. Goals
- [x] G1 — 訂單到貨、觸發顧客通知 ≤ 10 秒內排入佇列
- [x] G2 — 佇列中的通知 95% 以上 ≤ 60 秒內送達 LINE API
- [x] G3 — 失敗清單可在後台即時查看，店長可一鍵「標記已電聯」
- [x] G4 — 每月統計報表一鍵產出（總發送數、失敗數、各類型分布）
- [x] G5 — 時段外產生的顧客通知自動延至隔天 09:00 發送

---

## 4. Non-Goals（v1 不做）
- [x] ❌ 下單成功確認通知（顧客在 LINE 社群對話中已確認）
- [x] ❌ 會員相關通知（生日 / 點數到期 / 會員升等 / 儲值金餘額低）
- [x] ❌ 庫存過低警示（採購端另案處理）
- [x] ❌ 簡訊 / Email 備援（LINE 送不到 → 店長打電話跟進）
- [x] ❌ 顧客端細分類 opt-out（顧客要全關只能封鎖 OA）
- [x] ❌ 即時 dashboard（v1 只做每月報表，P1 再升級）
- [x] ❌ EDM / 行銷推播 / A/B test
- [x] ❌ P2P 客服對話（非通知範圍）
- [x] ⏸ App Push（原生 APP）— **v1 不做、P2+ 規劃**（很後面才做；使用者 2026-04-21 補充：APP 推出時同時支援下單通道與推播通道，架構預留 `app_push` channel）

---

## 5. User Stories

### 顧客
- [x] 作為顧客，我要在商品到店當天收到 LINE 通知，告知訂單編號與取貨期限
- [x] 作為顧客，我要在取貨期限前 1 天收到提醒，避免忘記取
- [x] 作為顧客，我要在逾期後收到通知，知道商品如何處理

### 店長
- [x] 作為店長，我要在店長群組即時收到「新團購訂單」通知，可立即備貨
- [x] 作為店長，我要收到「商品快過期」警示，優先安排出貨或促銷
- [x] 作為店長，我要收到「顧客逾期未取」通知，安排電話跟進
- [x] 作為店長，我要能在後台看「送不到的失敗清單」（限本店），勾選「已電聯」
- [x] 作為店長，我要能微調本店範本（例如加開店時間、地址）
- [x] 作為店長，我要能看本店每月發送統計

### 總部
- [x] 作為總部，我要維護全系統預設範本
- [x] 作為總部，我要看到全系統每月發送報表（總量、失敗率、各類型分布）
- [x] 作為總部，我要看全部門市的失敗清單

---

## 6. Functional Requirements

### 6.1 通知類型清單（v1）

| 代碼 | 對象 | 觸發事件 | 時機 | 時段限制 |
|---|---|---|---|---|
| `pickup_ready` | 顧客 | 訂單到店（`goods_receipt` 綁定 `customer_order`）| 立即 | 09:00–21:00 |
| `pickup_reminder` | 顧客 | 定時掃描（到期前 1 天）| 每日 job | 09:00–21:00 |
| `pickup_overdue` | 顧客 | 定時掃描（超過取貨期限）| 每日 job | **隨時** |
| `store_pickup_overdue` | 店長 | 同 `pickup_overdue` 觸發點 | 每日 job | 全天 |

> **已移除事件**：
> - `store_new_order`（Q7）— 團購店顧客 `+N` 留言下單、到貨前店長做不了事
> - `store_expiry_alert`（Q8）— 團購店多為短期預購模式、不存大量庫存、無效期警示需求

### 6.2 取貨期限
- [x] 預設 **5 天**（可由總部 `tenant_config` 覆寫）
- [x] 起算：`goods_receipt.received_at`
- [x] `pickup_reminder` 發送日：`received_at + 4 天`
- [x] `pickup_overdue` 發送日：`received_at + 6 天`

### 6.3 範本管理
- [x] `notification_templates` 兩層：
  - `scope = tenant`：總部層級預設
  - `scope = store, scope_id = store_id`：店長覆寫
- [x] 優先序：店長覆寫 > 總部預設
- [x] 變數代入（標準變數）：`{{customer_name}}` / `{{order_no}}` / `{{pickup_deadline}}` / `{{store_name}}` / `{{store_address}}` / `{{store_phone}}` / `{{order_items}}`
- [x] 範本修改走版本化（`notification_templates_history`），可回溯

### 6.4 時段規則
- [x] 顧客端 `quiet_hours = {start: 21:00, end: 09:00}`，對 `pickup_ready` / `pickup_reminder` 生效
- [x] 超出時段 → `status = queued_deferred`，`scheduled_at` 設隔天 09:00，由 job 批次放行
- [x] `pickup_overdue`（顧客）+ 所有店長通知 → 不受時段限制

### 6.5 發送流程
- [x] 上游呼叫 `rpc_enqueue_notification(...)` → 寫入 `notification_logs`（`status = queued` 或 `queued_deferred`）
- [x] Worker（Supabase Edge Function / Cron）輪詢 queue → 渲染範本 → 打 LINE API
- [x] 成功 → `status = sent`，記 `sent_at`、`line_message_id`
- [x] 失敗（API 錯誤）→ `status = failed`，記 `error_code`、`error_detail`
- [x] 顧客封鎖 OA 特例 → `status = blocked`（與一般 failed 區分，失敗清單呈現不同提示）

### 6.6 失敗處理
- [x] **不自動重試**（避免對封鎖用戶的疲勞轟炸）；v1 一次性失敗 = 放棄
- [x] 失敗自動進「失敗清單」頁面
- [x] 店長手動動作：`標記已電聯 / 新增備註 / 重發`
- [x] 重發走新 `notification_logs` 列（不改原失敗列，保留稽核）

### 6.7 統計報表
- [x] 每月自動產生：`notification_monthly_reports` 物化表（每月 1 號 02:00 job）
- [x] 欄位：`yyyymm, type, store_id, total_sent, total_failed, total_blocked`
- [x] 後台頁面：類型 × 門市 × 月份 三維查詢；店長只能看本店；行銷 / 總部看全部

---

## 7. Data Model (High Level)

```
notification_templates
  id (PK), tenant_id, scope (enum: tenant / store), scope_id,
  type (code), body (含 {{vars}}), version, active,
  created_by, updated_by, created_at, updated_at

notification_templates_history
  id, template_id (FK), version, body, changed_by, changed_at

notification_logs                 ← append-only
  id (PK), tenant_id, type (code),
  recipient_type (customer / store_group), recipient_id,
  variables JSONB, rendered_text,
  status (queued / queued_deferred / sent / failed / blocked),
  scheduled_at, sent_at, line_message_id,
  error_code, error_detail,
  source_module, source_ref_id,      -- 上游事件來源（冪等 key）
  created_at

notification_failure_followups
  id (PK), notification_log_id (FK),
  action (called / noted / resent), note,
  operator_id, created_at

notification_monthly_reports       ← 物化
  id, tenant_id, yyyymm, type, store_id,
  total_sent, total_failed, total_blocked,
  last_calculated_at
```

---

## 8. RPC / API

| RPC | 用途 |
|---|---|
| `rpc_enqueue_notification(p_type, p_recipient_type, p_recipient_id, p_variables, p_source_module, p_source_ref_id)` | 上游模組排入通知 |
| `rpc_mark_followup(p_log_id, p_action, p_note, p_operator)` | 店長標記失敗已處理 |
| `rpc_resend_notification(p_log_id, p_operator)` | 店長重發 |
| `rpc_upsert_template(p_scope, p_scope_id, p_type, p_body, p_operator)` | 新增 / 更新範本 |
| `rpc_compile_template(p_type, p_scope_id, p_variables) → text` | 純函數，前台預覽用 |
| `rpc_monthly_report(p_yyyymm, p_store_id?) → json` | 報表查詢 |

---

## 9. 權限（RBAC 摘要）

| 動作 | 店員 | 店長 | 行銷 | 總部老闆 |
|---|---|---|---|---|
| 看失敗清單（本店）| ❌ | ✅ | ❌ | ✅ |
| 看失敗清單（全店）| ❌ | ❌ | ❌ | ✅ |
| 標記已電聯 / 備註 | ❌ | ✅ | ❌ | ✅ |
| 重發通知 | ❌ | ✅ | ❌ | ✅ |
| 編輯本店範本 | ❌ | ✅ | ❌ | ✅ |
| 編輯總部預設範本 | ❌ | ❌ | ❌ | ✅ |
| 看每月報表（本店）| ❌ | ✅ | ✅ | ✅ |
| 看每月報表（全店）| ❌ | ❌ | ✅ | ✅ |
| 手動觸發 job | ❌ | ❌ | ❌ | ✅ |

---

## 10. 整合點

- **訂單 / 取貨模組**（上游，待建）：觸發 `pickup_ready` / `pickup_reminder` / `pickup_overdue` / `store_pickup_overdue`
- **採購 / 收貨模組**（上游）：`goods_receipts.received_at` → 起算取貨期限
- ~~**庫存模組**（上游）：`stock_lots.expiry_date` 臨近 → 觸發 `store_expiry_alert`~~（Q8 取消）
- **會員模組**（被讀）：解出顧客 `line_user_id`（`member_cards.line_user_id` 或 LIFF 綁定表）
- **LIFF 前端**（另案）：若未來開 opt-out 頁面會來呼叫本模組 API
- **LINE OA / Messaging API**（外部）：實際送達管道

---

## 11. 非功能需求

- [x] **延遲**：事件 → 排入 queue ≤ 10s；queue → 送達 95% ≤ 60s
- [x] **可用性**：LINE API 中斷時 queue 累積、不丟訊息、人為恢復後重試（P1）；v1 失敗即止
- [x] **冪等**：同一 `source_module + source_ref_id + type` 在 24h 內只能成功送出一次（避免重發）
- [x] **稽核**：`notification_logs` append-only；所有狀態轉換都有時間戳
- [x] **法遵**：範本需包含「取消訂閱」指引（說明封鎖 OA 即停止通知）
- [x] **監控**：失敗率 > 5% / 小時 → 告警總部

---

## 12. Open Questions

> 需使用者確認後才進 v0.2。

- [x] **Q1 訊息語氣 / 情感風格**：→ **總部預設商務正式（B）、各店可自行編輯覆寫**。（2026-04-21）

  **實作**：
  - `notification_templates` where `scope='tenant'` → 撰寫商務正式範本（總部預設）
  - 店長在後台可建 `scope='store', scope_id=<store_id>` 覆寫版（PRD §6.3 已規劃範本雙層）
  - 範本編輯權限：總部可改所有、店長僅改本店

  **範本範例（預設商務正式）**：
  ```
  親愛的客戶您好，
  您訂購的商品已到店，請依下列資訊辦理取貨：
  訂單編號：{{order_no}}
  商品：{{order_items}}
  取貨期限：{{pickup_deadline}}
  取貨地點：{{store_name}}（{{store_address}}）
  聯絡電話：{{store_phone}}
  感謝您的支持。
  ```

  店家若有特定客群風格（友善 / 俏皮）→ 自行覆寫本店範本。

- [x] **Q2 顧客 `line_user_id` 綁定策略**：→ **A LIFF 自綁為主 + 手動補綁備援**。（2026-04-21）

  **主流程 A**（顧客自助）：
  ```
  顧客掃 OA QR 加好友
  → OA webhook 取 line_user_id + 回「請點連結完成綁定」
  → 顧客點 → LIFF 開啟
  → LIFF 取當前 user_id + 請輸入手機
  → 系統查 members.phone_hash
      ├ 找到 → 綁 line_user_id 到會員
      └ 沒有 → 申辦新會員（手機 + 姓氏）+ 綁定
  ```

  **備援 手動綁定**（小幫手後台）：
  - 情境：顧客已加 OA 但不會用 LIFF / LIFF 綁定失敗 / 小幫手服務臨櫃顧客
  - 後台「會員綁定」頁面：
    - 從 OA Messaging API `GET /v2/bot/followers/ids` 取得所有好友 user_id 清單
    - 對每個未綁 user_id 顯示在「待綁定」區
    - 小幫手選一個 user_id → 搜尋會員（手機 / 姓名）→ 確認綁定
  - 或者：直接貼上 user_id（從 OA 後台 console 複製）+ 選會員
  - 權限：小幫手 / 店長以上

  **v0.2 schema 確認**：`members.line_user_id TEXT UNIQUE`（會員模組 P1 已規劃、v0.2 納入）

- [x] **Q3 無 `line_user_id` 的顧客處理**：→ **A 直接列失敗清單**。（2026-04-21）

  **流程**：
  - 發送時發現 `members.line_user_id IS NULL` → `notification_logs.status = 'blocked'`、`error_code = 'NO_LINE_USER_ID'`
  - 進入失敗清單 UI（店長本店 / 總部全部）
  - 店長人工處理：電聯 / 現場提醒 / LINE 社群留言 @ 他 / 手動標記「已電聯」
  - 顧客下次若加 OA + LIFF 綁定 → 未來通知自動恢復

  **不做**：Worker 每日重試（Q5-1 決不重試、避免封鎖用戶疲勞轟炸）

- [x] **Q4 `pickup_reminder` 掃描策略**：→ **A 每日 09:00 批次掃**。（2026-04-21）

  **實作**：
  - pg_cron / Edge Function scheduled：每日 09:00 跑
  - 掃：`customer_orders.pickup_deadline_at::date = CURRENT_DATE + 1`（明天到期）
  - 篩選 `status IN ('ready', 'partially_ready')` 且尚未發送過 `pickup_reminder`
  - 對每筆觸發 `rpc_enqueue_notification('pickup_reminder', ...)`
  - 簡單、cron 除錯容易、符合 Quiet hours 起點

- [x] **Q5 店長群組 `line_group_id` 管理**：→ **一店一群 + OA bot join event 抓 ID + LINE 內換管理員**。（2026-04-21）

  **規則**：
  - **一店一群**：每門市一個「{店名} 店務通知」群組
    - 店長、代班店長、副店長都在群內
    - OA bot 加入群組 → 有權發訊息
    - `locations.line_group_id` 儲存對應群組 ID

  **SOP（新門市上線）**：
  1. 總部或店長在 LINE 建新群組「{店名} 店務通知」
  2. 邀請 OA bot 加入
  3. Bot webhook 收到 `join` event → 寫入 `line_oa_webhooks` 表（含 `group_id`、時間戳）
  4. 總部後台「待綁定群組」清單顯示 → 管理員選該 group 對應的 store → `UPDATE locations SET line_group_id = <group_id>`
  5. 啟用後該店所有 store_* 通知都發此群組

  **店長離職**：
  - 群組本身**不動**、bot 權限**不動**
  - LINE 內部將群組管理員轉移給新店長（LINE 內建功能）
  - 系統端無需任何處理

  **v0.2 schema 變動**：
  ```sql
  ALTER TABLE locations ADD COLUMN line_group_id TEXT;
  CREATE TABLE line_oa_webhooks (
    id BIGSERIAL PRIMARY KEY,
    event_type TEXT NOT NULL,   -- 'follow' / 'unfollow' / 'join' / 'leave' / 'message' / ...
    source_type TEXT,           -- 'user' / 'group' / 'room'
    source_id TEXT,             -- user_id / group_id / room_id
    payload JSONB,
    resolved_store_id BIGINT,   -- 若 group 已綁 store
    created_at TIMESTAMPTZ DEFAULT NOW()
  );
  ```

- [x] **Q6 範本變數隱私**：→ **依通道分層：個人 OA 明文、群組強制 PII 遮罩**。（2026-04-21）

  | 變數 | 顧客 OA（個人） | 店長群組 |
  |---|---|---|
  | `{{customer_name}}` | 完整（王小明）| 遮罩（王 * 明）|
  | `{{customer_phone}}` | 完整 | 遮罩（0912-***-678）|
  | `{{customer_email}}` | 完整 | 遮罩（a***@x.com）|
  | `{{order_no}}` | 完整 | 完整（識別用，無隱私）|
  | `{{order_items}}` | 完整 | 完整（商品名無隱私）|
  | `{{pickup_deadline}}`, `{{store_name}}`, `{{store_address}}` | 完整 | 完整 |

  **實作**：
  - 範本渲染函式 `render_template(template, vars, channel_scope)` 依 `channel_scope` 決定是否 mask
  - `channel_scope`: `customer_oa`（個人）/ `store_group`（群組）
  - mask 邏輯同會員模組 Q12（`王 * 明` 保留頭尾）
  - 渲染完成的文字存 `notification_logs.rendered_text`（含 PII 狀態，稽核用、加密）

- [x] **Q7 `store_new_order` 合流策略**：→ **事件取消、不做此通知**。（2026-04-21）

  **業態理由**：團購店顧客透過 LINE 社群 `+N` 留言下單 → 小幫手登打進系統；到貨前店長做不了事，即時新訂單通知無實質價值。
  - §6.1 事件清單**移除** `store_new_order`
  - §10 整合點同步更新
  - 店長仍可從後台 dashboard 看即時訂單狀態（若需要）

- [x] **Q8 `store_expiry_alert` 合流策略**：→ **事件取消、不做此通知**。（2026-04-21）

  **業態理由**：團購店採短期預購模式、不存大量庫存（採購 → 配送 → 取貨週期短）、無臨期警示實質需求。若未來轉型為「常態備貨」模式、再加回此事件。
  - §6.1 事件清單**移除** `store_expiry_alert`
  - §10 整合點同步更新

- [x] **Q9 重發限制**：→ **每筆最多 3 次 + 每次冷卻 10 分鐘**。（2026-04-21）

  **規則**：
  - **次數上限**：同一 `notification_logs` 最多可重發 **3 次**（總共 4 次嘗試 = 1 原始 + 3 重發）
  - **冷卻時間**：兩次重發之間至少間隔 **10 分鐘**（避免誤點連發）
  - 超過上限 → UI「重發」按鈕 disable、顯示「已達上限、請電聯顧客」
  - 冷卻期間 → 按鈕顯示倒數 `剩餘 X 分鐘`
  - 重發每次走新 `notification_logs` row（保留稽核）、原 failed row 不動

  **schema 擴充**：
  ```sql
  ALTER TABLE notification_logs
    ADD COLUMN resend_of BIGINT REFERENCES notification_logs(id), -- 重發自哪筆
    ADD COLUMN resend_count INTEGER NOT NULL DEFAULT 0;            -- 總重發次數（原始紀錄累計）
  ```

  兩個閾值可於 `tenant_settings` 調整：`notification_resend_max` / `notification_resend_cooldown_minutes`。

- [x] **Q10 跨時段延遲的精確行為**：→ **延到下個營業日 09:00 + 取貨期限順延**。（2026-04-21）

  **子題 1 決定（B）**：
  - 延遲通知發送時不只等 quiet hours 結束、還要考慮門市營業日
  - `locations` 新增 `business_days` + `holidays` 欄位
  - 實際 `scheduled_at` = 下一個「營業日的 09:00」

  **子題 2 決定（Y）**：
  - 通知被延遲 N 小時 → 取貨期限 `pickup_deadline_at` 也順延 N 小時
  - 保證顧客實際收到通知後仍有**完整**的取貨天數

  **v0.2 schema 變動**：
  ```sql
  ALTER TABLE locations
    ADD COLUMN business_days SMALLINT[]
      DEFAULT '{1,2,3,4,5,6,7}',       -- 1=週一 ... 7=週日 預設全年無休
    ADD COLUMN holidays DATE[]
      DEFAULT '{}';                     -- 特殊休息日（農曆年、老闆公休）

  ALTER TABLE notification_logs
    ADD COLUMN deferred_minutes INTEGER DEFAULT 0;  -- 延遲了多久
  ```

  **邏輯**：
  1. 產生通知 → 檢查目前時間是否在顧客 quiet hours 內（21:00-09:00）
  2. 若是 → 計算「下一個營業日的 09:00」：
     - 從明天開始尋找、跳過 `holidays` 和非 `business_days`
     - 找到符合的日期 → `scheduled_at = 該日 09:00`
     - 計算 `deferred_minutes = scheduled_at - NOW()`（分鐘數）
  3. 發送時一併更新 `customer_orders.pickup_deadline_at += deferred_minutes`
  4. 寫 audit log（顧客可主張「我有少天、請客服查」）

  **UI**：顧客在 LIFF 看訂單時，若有被延遲、顯示「原期限 X、因通知延遲調整為 Y」

- [x] **Q11 失敗清單保留期限**：→ **90 天**。（2026-04-21）

  **規則**：
  - **UI 顯示**：90 天內的失敗件（店長可點「標記已電聯」/「加備註」）
  - **Ledger 保留**：`notification_logs` 永久不刪（7 年稽核需求、同其他模組）
  - 90 天後自動 archive → UI 失敗清單不顯示、但歷史查詢 API 仍可撈到
  - 實作：查詢加 `AND created_at > NOW() - INTERVAL '90 days'`
  - `tenant_settings.notification_failure_ui_retention_days DEFAULT 90` 可調

- [x] **Q12 LINE OA 月推播額度與成本**：→ **Pilot 實測後再決定方案（不鎖定）**。（2026-04-21）

  **量估算（三情境，供參考）**：
  | 情境 | 月推播量 | 最佳方案 | 月成本 |
  |---|---|---|---|
  | 保守 | 2 萬則（100 店 × 100 單 × 2 通知）| Stack | NT$ 1,800 |
  | 中等 | 9 萬則（100 店 × 300 單 × 3 通知）| Stack + 超量 | ~NT$ 11,550 |
  | 積極 | 24 萬則（100 店 × 600 單 × 4 通知）| Stack + 超量 | ~NT$ 31,600 |

  **決策**：
  - **不在 v0.1 鎖定方案**（使用者 2026-04-21 要「再看看怎麼付費」）
  - 先從免費方案開始、或沿用現有方案
  - Pilot 階段累積真實用量、2~3 個月後依實際數據選方案
  - 可能選項：保持免費超量付費、升級 Light / Stack、企業方案議價、合流優化（減少推播數）

  **必做追蹤**：
  - 月成本 dashboard 即時監控（§11 已規劃）
  - 超量警示：接近月度配額時提前通報老闆
  - 以上追蹤納入新 issue（catalyzed）

---

## 13. 下一步
- [ ] 回答 Q1~Q12 → 進入 v0.2（展開 Edge Function、LINE API wrapper、排程 job 規劃）
- [ ] 確認「訂單 / 取貨模組」PRD 後補事件來源對齊（本模組消費）
- [ ] Spike：LINE Messaging API 發送節流（100 則 / 分鐘）
- [ ] Spike：`line_user_id` 綁定流程（含 LIFF 首綁）
- [ ] LINE OA 月推播量估算 + 方案選擇

---

## 相關連結
- [[PRD-會員模組]] — `line_user_id` 來源
- [[PRD-訂單取貨模組]] — 主要事件來源（待建）
- [[PRD-庫存模組]] — `stock_lots` 臨期事件來源
- [[PRD-採購模組]] — `goods_receipts` 收貨事件來源
- [[專案總覽]]
