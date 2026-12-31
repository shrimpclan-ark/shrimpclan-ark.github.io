> **入館說明（史料）**
> 來源：`cmwang2021/openclaw-zero-to-hero`，提交 `3b27c4c`（2026-02-13，唯一提交）
> 入館：2027-01-01，依「openclaw-zero-to-hero 審查意見與提案 A」入館，收於 `history/openclaw-zero-to-hero/`
> 注意：本文為 2026-02 快照。Firebase Studio／IDX 相關內容隨服務於 2027-03-22 關閉而到期；原文模板中的 antigravity 模型與 perplexity 搜尋已停用，切勿照抄。
> 原倉封存：GitHub Archive（唯讀、可逆），由 AGY 工單處理。

---

# OpenClaw 安全加固專章 (Security)

本專案將安全性視為核心，特別是在對外公開的雲端環境中。

---

## 1. 最小暴露面與 Gateway 認證
**規則**：Gateway 只要對外暴露，就必須開啟認證。
- **配置** (`openclaw.json`)：
  ```json
  {
    "gateway": {
      "auth": {
        "mode": "token",
        "token": "${OPENCLAW_GATEWAY_TOKEN}"
      }
    }
  }
  ```
- **建議**：將 `OPENCLAW_GATEWAY_TOKEN` 設為長隨機字串。

## 2. Reverse Proxy 與可信代理
當您使用 Nginx、Caddy 或 Cloud Workstations 的 Proxy 時，必須配置 `trustedProxies`。
- **為什麼？**：防止偽造的 `X-Forwarded-For` 請求，並正確判定連線來源。
- **配置**：
  ```json
  {
    "gateway": {
      "trustedProxies": ["127.0.0.1"]
    }
  }
  ```
- **核心警告**：您的 Proxy **必須**配置為「覆寫」而非「追加」`X-Forwarded-For` 標頭，以避免 Spoofing 攻擊。

## 3. Control UI 的來源限制
透過 `allowedOrigins` 限制哪些網域可以與您的 Gateway 建立連線。
- **配置範例**：
  ```json
  {
    "gateway": {
      "controlUi": {
        "allowedOrigins": ["https://*.cloudworkstations.dev"]
      }
    }
  }
  ```

## 4. 基礎設施安全：Workstations allowedPorts
如果您有權限修改 Workstation 設定，應限制可對外存取的埠號：
- **GCloud 指令範例**：
  ```bash
  gcloud workstations configs update [CONFIG_NAME] \
    --allowed-ports=80,18789
  ```
這能確保除了必要的 Web 與 OpenClaw 埠號外，其餘服務不會意外暴露。

## 5. 檔案安全與 .gitignore
- `.env` 權限應設為 `600`。
- 本專案已內建 `.gitignore`，請確保不要將 `~/.openclaw` 內容提交至版本控制。
