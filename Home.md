# new_erp — 團購店 ERP

> **業態**：團購店 / **規模**：總倉 1 + 門市 100 + SKU 15,000
> **狀態**：v0.1 設計階段（PRD + DB schema 完成，實作尚未開始）

---

## 快速導覽

### 📦 模組文件

| 模組 | 總覽 | PRD | DB 設計 | Open Questions |
|---|---|---|---|---|
| **商品** | [商品模組](商品模組) | [PRD](PRD-商品模組) | [DB](DB-商品模組) | 13/13 ✅ |
| **會員** | [會員模組](會員模組) | [PRD](PRD-會員模組) | [DB](DB-會員模組) | 16/16 ✅ |
| **庫存** | [庫存模組](庫存模組) | [PRD](PRD-庫存模組) | [DB](DB-庫存模組) | 8/8 ✅ |
| **採購** | [採購模組](採購模組) | [PRD](PRD-採購模組) | [DB](DB-進貨模組) | 10/10 ✅ |
| **銷售** | [銷售模組](銷售模組) | [PRD](PRD-銷售模組) | [DB](DB-銷售模組) | 12/12 ✅ |
| **條碼** | — | [PRD](PRD-條碼模組)（已併入商品）| — | — |

### 🚧 待建立模組

- [訂單取貨模組](訂單取貨模組) — **PRD v0.1 + Open Questions 16/16 ✅**（待建 DB schema）
- [通知模組](通知模組) — **PRD v0.2 完成** ✅（加盟店模式、每店獨立 OA、3 種通知模式可選）
- [應付帳款模組](應付帳款模組) — 採購結帳後的財務管理
- [LIFF 前端](LIFF前端) — **PRD v0.1 + 14/14 Q&A ✅**（P1 實作另案 repo `new_erp_liff`）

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

- **設計文件**：[docs/](https://github.com/www161616/new_erp/tree/main/docs) 共 12 份
- **SQL schemas**：[docs/sql/](https://github.com/www161616/new_erp/tree/main/docs/sql) 5 份
- **Issues**：[54 個開放中](https://github.com/www161616/new_erp/issues)
- **Milestones**：[6 個 phase](https://github.com/www161616/new_erp/milestones)
- **技術棧**：PostgreSQL 15+ / Supabase（auto-gen + RPC + RLS + Edge Functions）

---

## 下一步

1. 完成銷售模組 Open Questions
2. 建立訂單 / 通知 / 應付帳款 PRD
3. 開始 v0.2 schema 變動（stock_lots、reserve RPC、年度到期 job…）
4. Pilot 門市選定 + 全盤計劃
