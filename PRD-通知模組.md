---
title: PRD - 通知模組
module: Notification
status: draft-v0.1
owner: alex.chen
created: 2026-04-21
tags: [PRD, ERP, 通知, Notification, LINE, SMS, Email]
---

# PRD — 通知模組（Notification Module）

> **跨模組事件推播樞紐**：統一處理會員 / 訂單 / 庫存 / 採購 / 銷售各模組產生的事件，推播到 **LINE OA / SMS / Email** 三種通道。
>
> v0.1 checklist 版。

---

## 1. 模組定位

- [ ] **事件驅動架構**：其他模組發事件 → 本模組消費 → 根據收件人偏好 + 事件類型選通道
- [ ] **不是行銷自動化引擎**：不做 drip campaign / A/B test / EDM 排程（那些屬行銷模組，P2+）
- [ ] **統一 API**：其他模組不需要知道 LINE / SMS / Email 細節，只呼叫 `rpc_enqueue_notification(event_type, payload, recipient_scope)`
- [ ] **失敗處理**：重試 + 去重 + 退訂尊重
- [ ] **通道**：
  - **v1 僅 LINE OA**（使用者 2026-04-21 明確表示「不用 email 跟 SMS」）
  - 沒加 LINE OA 的顧客 v1 不收推播（自然門檻、取貨靠現場提醒 / 員工系統通知中心）
  - **P2+ 才擴充 `app_push`**（很後面才做，但架構要預留；原生 APP 推出後同時作為推播 + 下單通道）
  - Email / SMS v1 完全不做、P2+ 評估

---

## 2. 核心架構

```
┌─────────────────────────────────────────────────────┐
│ 其他模組                                             │
│ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐       │
│ │ 會員 │ │ 訂單 │ │ 庫存 │ │ 採購 │ │ 銷售 │ …     │
│ └──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘       │
│    │        │         │         │         │          │
│    └────────┴─────────┴─────────┴─────────┘          │
│              │ rpc_enqueue_notification               │
│              ▼                                        │
│    ┌──────────────────────────────────────┐          │
│    │ notification_events（佇列）            │          │
│    │  event_type, payload, recipient_*,    │          │
│    │  scheduled_at, status                 │          │
│    └────────┬─────────────────────────────┘          │
│             │                                         │
│             ▼                                         │
│    ┌──────────────────────────────────────┐          │
│    │ notification_dispatcher（排程 job）    │          │
│    │  - 讀 notification_templates          │          │
│    │  - 應用 recipient preferences         │          │
│    │  - 依通道優先序投遞                    │          │
│    │  - 寫 notification_deliveries log     │          │
│    └────────┬─────────────────────────────┘          │
│             │                                         │
│   ┌─────────┼──────────┐                             │
│   ▼         ▼          ▼                             │
│ LINE OA   SMS       Email                            │
│ (Supabase Edge Functions 呼叫外部 API)                │
└─────────────────────────────────────────────────────┘
```

---

## 3. 名詞定義

- [ ] **事件（Event）**：某模組發生的可推播動作（例：`order.ready_for_pickup`）
- [ ] **範本（Template）**：事件對應的訊息內文 + 變數佔位符
- [ ] **通道（Channel）**：`line_oa` / `sms` / `email` 三種傳遞管道
- [ ] **投遞（Delivery）**：一次實際推送嘗試的紀錄
- [ ] **收件人（Recipient）**：member / operator（員工）
- [ ] **偏好（Preference）**：收件人可選退訂某類事件 / 指定通道
- [ ] **退訂（Unsubscribe）**：完全不再接收某類訊息（法遵要求）

---

## 4. Goals

- [ ] G1 — 事件觸發 → 推播送達 P95 < 60 秒
- [ ] G2 — LINE OA 成本控制：每月 < 月度免費額度（或可接受付費額）
- [ ] G3 — SMS 僅在緊急 / LINE 送達失敗時使用（降低成本）
- [ ] G4 — 失敗重試 3 次後仍失敗 → 降級到下一通道
- [ ] G5 — 顧客可在 LIFF 自助管理訊息偏好
- [ ] G6 — 去重：同一事件 ID 不重複推播（系統出錯重跑時保護）
- [ ] G7 — 稽核：每筆投遞可追（who、when、channel、status、content）

---

## 5. Non-Goals（v1 不做）

- [ ] ❌ **Email 通道**（v1 不做、P2+ 評估）
- [ ] ❌ **SMS 通道**（v1 不做、P2+ 評估；成本考量）
- [ ] ❌ **行銷自動化**（drip / campaign engine 屬行銷模組 P2）
- [ ] ❌ **A/B test 訊息 AB 測試**
- [ ] ❌ **LINE 社群 (OpenChat) 推播**（無 API）
- [ ] ⏸ **App Push（原生 APP）** — **v1 不做、P2+ 規劃**（很後面才做）。未來推出自有 APP 時新增 `app_push` 通道（APNS iOS / FCM Android）；APP 同時支援下單（擴展訂單模組成為另一下單管道，與 LINE 社群並存）
- [ ] ❌ **Webhook 給外部第三方**（P1）
- [ ] ❌ **語音通話 / WhatsApp**

---

## 6. 事件目錄（現行累積）

**v1 所有事件統一通道：LINE OA**。收件人需先加 OA 好友、未加者 v1 不推播。

### 6.1 會員模組（Member）
| 事件 ID | 觸發時機 | 收件人 |
|---|---|---|
| `member.registered` | 新會員申辦完成 | member |
| `member.tier_upgraded` | 等級升級 | member |
| `member.tier_downgraded` | 等級降級（30 天緩衝前）| member |
| `member.birthday` | 生日當日 | member |
| `member.points_expiring` | 12/1 點數即將到期 | member |
| `member.gdpr_deleted` | GDPR 刪除完成 | member |

### 6.2 訂單 / 取貨模組（Order）
| 事件 ID | 觸發時機 | 收件人 |
|---|---|---|
| `order.confirmed` | 訂單建立 | member |
| `order.ready_for_pickup` | 到貨完成（**美食列車：到貨前 2 小時**）| member |
| `order.pickup_reminder` | 取貨前 2 天 | member |
| `order.pickup_expiring_today` | 取貨當天最後提醒 | member |
| `order.pickup_expired` | 逾期處理完成 | member |
| `order.waitlist_promoted` | 候補補到 | member |
| `order.shortage_unfulfilled` | 短缺未滿足 | member |
| `campaign.closed` | 活動結單 | 小幫手 |
| `campaign.expired_threshold` | 逾期 ≥10 筆（Q15） | **門市店長** |

### 6.3 庫存模組（Inventory）
| 事件 ID | 觸發時機 | 收件人 |
|---|---|---|
| `inventory.near_expiry` | 商品 N 天內到期 | 店長 |
| `inventory.lot_expired` | 批次已過期 | 店長 |
| `inventory.low_stock` | 低於補貨點 | 採購員 |
| `inventory.transfer_request` | 門市互調發起 | 總部 + 雙方店長 |

### 6.4 採購模組（Purchase）
| 事件 ID | 觸發時機 | 收件人 |
|---|---|---|
| `purchase.pr_emergency` | 店長緊急 PO（金額 > 閾值） | 老闆 |
| `purchase.pr_created_from_campaign` | 結單自動產 PR | 採購員 |
| `purchase.gr_confirmed` | 收貨完成 | 小幫手 |
| `purchase.po_overdue` | PO 超過預期到貨 X 天 | 採購員 |

### 6.5 銷售模組（Sales）
| 事件 ID | 觸發時機 | 收件人 |
|---|---|---|
| `sales.credit_limit_exceeded` | B2B 超額下單 | 財務 + 老闆 |
| `sales.daily_reconcile_flagged` | 日結差異 ≥ 100 元 或 ≥ 1% | 老闆 |
| `sales.pos_discount_flagged` | POS 異常大折扣（報表用） | — 無推播（月報）|

**員工收件**：操作員（小幫手 / 店長 / 採購員 / 老闆）v1 也透過 LINE OA 收通知（需個別加 OA）。未加 OA 的員工可在系統後台 dashboard 看通知清單（內建通知中心 UI）。

---

## 7. Functional Requirements

### 7.1 事件入口 API

- [ ] `rpc_enqueue_notification(event_type, payload, recipient_type, recipient_id, scheduled_at DEFAULT NOW())` → 回 notification_id
- [ ] 其他模組呼叫此 RPC 即完成事件發送
- [ ] 若 `scheduled_at > NOW()` → 排程發送
- [ ] 寫入 `notification_events` 佇列

### 7.2 範本系統（Template）

- [ ] `notification_templates`：
  - `event_type` + `channel` + `locale`（v1 僅 zh-TW）
  - `subject`（Email / SMS 用）+ `body` with 變數 `{{name}}`, `{{order_no}}`, ...
  - 變數來源 = event.payload JSONB
  - 可編輯（老闆 / 行銷可在系統維護）
- [ ] 範本缺失 → 使用 fallback 「系統通知」預設訊息

### 7.3 通道投遞（Dispatch）

- [ ] **排程 job**（每分鐘跑）：讀 `notification_events where status='pending' and scheduled_at <= NOW()`
- [ ] 對每筆：
  1. 讀收件人 + 偏好
  2. 選通道（依偏好 > 事件建議 > 預設 LINE OA）
  3. 取範本、渲染變數
  4. 呼叫通道 Edge Function（`send_line_oa` / `send_sms` / `send_email`）
  5. 寫 `notification_deliveries` log（含 response）
  6. 成功 → `event.status='sent'`
  7. 失敗 → 重試（最多 3 次、指數退避）→ 全失敗降級下一通道
- [ ] **去重**：`event.dedup_key`（例：`order-123-ready`），同 key 24 小時內不重發

### 7.4 通道實作

#### LINE OA Messaging API
- [ ] Edge Function `send_line_oa`：
  - 取 `member.line_user_id`（會員要先加 LINE OA 好友才有）
  - 呼叫 `POST /v2/bot/message/push` with `to: user_id`
  - 無 line_user_id → fallback 到 Email / SMS
- [ ] 訊息類型：`text`（主力）、`flex`（富文字卡片、取貨通知用）
- [ ] 配額監控：每月 ≤ 200 條免費（500 推播 channel / 月）；付費方案觸發通報

#### SMS（台灣簡訊王 / Twilio / 三竹）
- [ ] Edge Function `send_sms`
- [ ] 供應商 v0.2 決定（推薦：**三竹**，台灣本土服務、價格便宜 ~NT$ 1/則）
- [ ] 內容限制：70 字 / 140 字（中文）
- [ ] 成本追蹤：每月總量 / 總成本 dashboard

#### Email（Supabase + Resend / SendGrid）
- [ ] Edge Function `send_email`
- [ ] 供應商 v0.2 決定（推薦：**Resend**，便宜、DX 佳）
- [ ] 支援 HTML 範本 + plain text fallback
- [ ] 退信處理：bounce → member.email_status 標記

### 7.5 收件人管理

- [ ] **Member 收件人**：`members` 表，需要 `line_user_id`（LIFF 綁定時取）+ `phone_hash` + `email_enc`
- [ ] **Operator 收件人**：`operators`（員工，複用 Supabase auth.users）+ 通知偏好
- [ ] **退訂**：`notification_unsubscribes(recipient_type, recipient_id, event_type, created_at)`
  - 全退：某人不接收任何訊息
  - 部分退：某人只退特定事件（例：`member.birthday` 但保留 `order.ready_for_pickup`）
  - 法定不可退（例：訂單取貨、GDPR 通知）→ 白名單，退訂無效

### 7.6 偏好管理 UI

- [ ] **LIFF 前端**（另案）：顧客可設：
  - 通道：偏好 LINE / Email / SMS
  - 事件退訂
  - 查歷史推播紀錄
- [ ] **後台**：員工可設通知偏好

### 7.7 LINE OA 綁定流程

- [ ] 顧客掃 OA QR code 加好友
- [ ] OA 自動發歡迎訊息 + LIFF 連結
- [ ] 顧客進 LIFF → 系統取 LINE `user_id` → 綁到會員（`members.line_user_id`）
- [ ] 首次綁定 → 顧客可選主要頻道（若有加社群）→ 建立 alias
- [ ] Webhook 接收 OA 事件（follow / unfollow / message）→ 更新會員狀態

### 7.8 觀測 / Dashboard

- [ ] 每日寄送統計：各通道總數、成功率、成本
- [ ] 失敗率異常通報（某通道成功率 < 95% → 通報管理員）
- [ ] LINE API quota 剩餘
- [ ] 月成本報表（SMS 花費、Email 花費、LINE 付費方案）

---

## 8. 非功能需求（NFR）

- [ ] **效能**：事件入隊 < 50ms；排程 job 每分鐘 pull 可處理 1000+ 事件
- [ ] **可靠性**：去重 + 重試 + 降級，確保重要訊息（取貨通知）必達
- [ ] **成本**：SMS 月預算上限（預設 NT$ 500 / 月，超過警報）
- [ ] **法遵**：
  - 退訂機制（個資法 / GDPR 要求）
  - Email 必帶 `unsubscribe` 連結
  - SMS 短碼符合 NCC 規範
- [ ] **稽核**：`notification_deliveries` 保留 2 年（與訂單截圖同）
- [ ] **多租戶**：所有表帶 `tenant_id`

---

## 9. 權限（RBAC）

| 權限 | 老闆 | 行銷 | 小幫手 | 店長 | 店員 |
|---|:-:|:-:|:-:|:-:|:-:|
| 編輯範本 | ✅ | ✅ | ❌ | ❌ | ❌ |
| 手動觸發事件 | ✅ | ✅ | ✅（本店）| ✅（本店）| ❌ |
| 查送達紀錄 | ✅ | ✅ | ✅ | ✅（本店）| ❌ |
| 查成本 / Quota | ✅ | ✅ | ❌ | ❌ | ❌ |
| 代用戶退訂 | ✅ | ✅ | ❌ | ❌ | ❌ |

---

## 10. 資料模型草稿

- [ ] `notification_events` — 事件佇列（pending / processing / sent / failed）
- [ ] `notification_templates` — 範本（event_type × channel × locale）
- [ ] `notification_deliveries` — 投遞紀錄（每次嘗試）
- [ ] `notification_unsubscribes` — 退訂紀錄
- [ ] `notification_preferences` — 偏好設定（recipient → channel / events）
- [ ] `line_oa_webhooks` — LINE OA webhook event log

---

## 11. 與其他模組整合

- [ ] **會員**：取 `line_user_id`, `email_enc`, `phone_hash`；提供 6 種事件
- [ ] **訂單**：提供 10+ 種事件；取貨流程核心
- [ ] **庫存**：近期到期、互調通知
- [ ] **採購**：緊急 PO、GR 完成
- [ ] **銷售**：信用額度、日結差異
- [ ] **LIFF 前端**：顯示推播歷史、退訂管理

---

## 12. 驗收準則（Acceptance Criteria）

- [ ] 訂單到貨 → 60 秒內顧客 LINE 收到取貨通知
- [ ] 顧客沒加 OA → 自動 fallback 到 Email（有 email）/ SMS
- [ ] 重發同事件 ID 24 小時內 → 只送一次（去重）
- [ ] LINE API 故障 → 自動重試 3 次後降級到 Email
- [ ] 顧客 LIFF 退訂「生日通知」→ 次年生日不收
- [ ] 法定通知（取貨逾期）即使退訂仍會發
- [ ] SMS 月花費 > NT$ 500 → 老闆收預警
- [ ] 範本編輯測試：改一個字 → 新推播即時套用

---

## 13. Open Questions

### 架構 / 事件模型
- [ ] **Q1 事件觸發方式**：各模組直接 RPC 入隊，還是用 Postgres LISTEN/NOTIFY pub-sub？還是 Supabase Realtime？
- [ ] **Q2 去重強度**：`dedup_key` + 24h window 夠嗎？還是永久去重？
- [ ] **Q3 排程精度**：每分鐘 poll 還是即時觸發（Edge Function 直呼）？

### 通道選擇
- [ ] **Q4 SMS 供應商**：三竹 / Twilio / 簡訊王 / 華信？v1 先選一家。
- [ ] **Q5 Email 供應商**：Resend / SendGrid / Mailgun / Amazon SES？
- [ ] **Q6 LINE OA 方案**：免費方案（200 則 / 月）還是付費？預估量級 vs 預算
- [ ] **Q7 降級優先序**：LINE 失敗 → 降 Email 還是 SMS？或依事件重要性差異化？

### 偏好 / 退訂
- [ ] **Q8 退訂粒度**：全退 / 事件類別 / 單一事件三層，哪層必要？
- [ ] **Q9 法定強制事件清單**：哪些事件即使退訂也要發？
- [ ] **Q10 預設通道**：新註冊會員預設收哪些通道？（LINE 為主？Email 備援？）

### 法遵 / 安全
- [ ] **Q11 GDPR / 個資法**：送出的訊息含 PII（姓名 / 電話 / 訂單號）要不要加密 log？
- [ ] **Q12 Email 退信處理**：軟 bounce / 硬 bounce 如何區分？幾次硬 bounce 停用該 email？

### 行銷融合
- [ ] **Q13 行銷事件是否納入**：生日祝賀、促銷推播要走本模組還是另獨立行銷模組？
- [ ] **Q14 批量推播支援**：一次推 1000 人同一訊息（促銷）本模組要做？還是另做？
- [ ] **Q15 頻率限制**：同一顧客一天最多推幾次？避免 spam

---

## 14. 下一步
- [ ] 回答 Q1~Q15 → 進入 v0.2（DB schema + Edge Functions POC）
- [ ] 申請 LINE OA（若還沒有）
- [ ] 選 SMS / Email 供應商
- [ ] Spike：LINE Messaging API 驗證流程
- [ ] Spike：Resend / SendGrid 整合 Edge Function
- [ ] 建 `docs/DB-通知模組.md` + `docs/sql/notification_schema.sql`

---

## 相關連結
- [[PRD-會員模組]] — 6 種事件、LINE user_id / email 來源
- [[PRD-訂單取貨模組]] — 10+ 種事件、核心推播需求
- [[PRD-庫存模組]] — 效期 / 互調通知
- [[PRD-採購模組]] — 緊急 PO / GR 通知
- [[PRD-銷售模組]] — 信用額度 / 日結差異通知
- [[LIFF前端]] — 顧客偏好管理 UI
- [專案總覽](Home)

---

## 已累積決策（跨模組）

- **LINE 社群無 API**：本模組不對社群推播（只對 LINE OA / SMS / Email 三通道）
- **顧客雙加**：加社群看團購 + 加 OA 收通知（會員模組 Q1）
- **美食列車當天取**：推播時機提前（訂單模組 Q9）
- **逾期 ≥10 筆通知店長**（非老闆）（訂單 Q15）
- **日結差異 ≥100 元 或 ≥1% 通知老闆**（銷售 Q11）
- **B2B 信用額度超額通知財務 / 老闆**（銷售 Q1）
- **點數次年底過期，12/1 推播提醒**（會員 Q4）
- **稽核 2 年留存**（同訂單截圖標準）
- **多租戶** + **稽核四欄位** 慣例
