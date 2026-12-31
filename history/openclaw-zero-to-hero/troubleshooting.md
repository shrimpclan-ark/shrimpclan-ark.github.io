> **入館說明（史料）**
> 來源：`cmwang2021/openclaw-zero-to-hero`，提交 `3b27c4c`（2026-02-13，唯一提交）
> 入館：2027-01-01，依「openclaw-zero-to-hero 審查意見與提案 A」入館，收於 `history/openclaw-zero-to-hero/`
> 注意：本文為 2026-02 快照。Firebase Studio／IDX 相關內容隨服務於 2027-03-22 關閉而到期；原文模板中的 antigravity 模型與 perplexity 搜尋已停用，切勿照抄。
> 原倉封存：GitHub Archive（唯讀、可逆），由 AGY 工單處理。

---

# 故障排除指南 (Troubleshooting)

## 🛠️ 第一級症狀：Disconnected (1008)

### 症狀 A：`unauthorized: gateway token mismatch`
- **原因**：Control UI 存取的 Token 與 Gateway 目前執行的 Token 不一致。
- **一鍵修復**：
    1.  找到啟動腳本印出的 **Tokenized Dashboard URL**（包含 `?token=...`）。
    2.  或在 Control UI 的 **Settings** 介面中重新貼入您在 `.env` 設定的 `OPENCLAW_GATEWAY_TOKEN`。

### 症狀 B：`Policy Violation` (Origin/Host mismatch)
- **原因**：代理環境下的 Origin 檢查失敗。
- **檢查清單**：
    - `openclaw.json` 是否有 `"trustedProxies": ["127.0.0.1"]`？
    - `allowedOrigins` 是否包含 `https://*.cloudworkstations.dev`？

---

## 🛠️ 其他常見症狀決策樹

### 1. UI 完全打不開 / 連不上 (Time Out)
- [ ] 是否正確使用原生網址？格式應為 `https://18789-....cloudworkstations.dev`。
- [ ] 執行 `openclaw health --json` 檢查 Gateway 是否活著。

### 2. 斷線 Code 1006 (無 Reason)
- [ ] **HTTPS 檢查**：是否在非安全連線 (HTTP) 下開啟？UI 必須在 Secure Context 運行。
- [ ] **日誌檢查**：執行 `openclaw logs --follow` 監控是否有異常丟棄。

### 3. 環境與命令錯誤
- **`command not found: node`**：刪除 `~/.npmrc` 中的 `prefix` 設定，重開終端機。
- **`Failed to connect to bus`**：不要使用 `gateway start`，改用 `openclaw gateway`。

---

## 🔍 健康檢查驗收
`openclaw health --json` 是您的最終驗證手段。
- 若 Gateway 不可達或探測失敗，該命令會以 **非零 (non-zero)** 退出。
- 腳本中使用範例：`openclaw health --json || echo "Gateway is down"`。
