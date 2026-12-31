> **入館說明（史料）**
> 來源：`cmwang2021/openclaw-zero-to-hero`，提交 `3b27c4c`（2026-02-13，唯一提交）
> 入館：2027-01-01，依「openclaw-zero-to-hero 審查意見與提案 A」入館，收於 `history/openclaw-zero-to-hero/`
> 注意：本文為 2026-02 快照。Firebase Studio／IDX 相關內容隨服務於 2027-03-22 關閉而到期；原文模板中的 antigravity 模型與 perplexity 搜尋已停用，切勿照抄。
> 原倉封存：GitHub Archive（唯讀、可逆），由 AGY 工單處理。

---

# OpenClaw × 雲端願景藍圖 (Vision Blueprint)

> **目標**：讓 OpenClaw 從「我能用」→「團隊能用」→「社群能複製」→「可以長期維運與擴張」。

本藍圖將願景轉化為具體的 Repo 實作路徑，確保每一項規劃都有對應的文件、腳本與設定。

---

## 1. 入口願景：Workstations URL 作為「雲端 localhost」
在 Firebase Studio (Cloud Workstations) 中，我們捨棄不穩定的 ngrok，改用 Google 原生提供的連線方式：
- **URL 格式**：`https://PORT-WORKSTATION_NAME.CLUSTER_ID.cloudworkstations.dev`
- **意義**：將 Workstations 視為一個安全、可分享且受控的雲端開發入口。

## 2. 安全願景：最小暴露面 + 可信 Proxy
我們建立「零信任」基準線：
- **強制驗證**：Gateway 對外暴露一律啟用 Token 或 Password。
- **可信鏈條**：在 Reverse Proxy 環境下，正確設定 `gateway.trustedProxies` 並確保 Proxy 覆寫 `X-Forwarded-For`，防止偽造存取。

## 3. 連線願景：可控的錯誤處理
- **1008 (Token Mismatch)**：不再是盲猜問題，而是一鍵修復的症狀。啟動腳本會自動輸出 `tokenized dashboard URL`。
- **allowedPorts 防線**：利用 Workstations 的 `allowedPorts` 功能，將可存取範圍縮至最小，降低掃描風險。

## 4. 演進路線圖 (Evolution Roadmap)

### Phase A：個人可用 (Day 0)
- [x] Workstations 運行 Gateway + Control UI。
- [x] 使用原生 URL 直連（免 ngrok）。
- [x] 通過 `openclaw health --json` 驗證。

### Phase B：團隊可複製 (Week 1)
- [ ] 所有配置收斂至 `scripts/` 與 `configs/*.template`。
- [ ] 建立標準 SOP：填寫 `.env` -> 啟動 -> 開啟 Tokenized URL -> 連線。
- [ ] 完善 1008 與 trustedProxies 文件。

### Phase C：可產品化 (Week 2+)
- [ ] 導入反向代理 (Nginx/Caddy) 統一 TLS 與審計。
- [ ] 配置可觀測性：Health Check 標準化 + Log 監控。
- [ ] 將環境從 Dev (Workstations) 擴展至 Staging/Prod (VM/K8s)。

---

## 5. Repo 落地對照表
- **Vision** -> `docs/vision.md`
- **Networking** -> `docs/firebase-studio.md` (Workstations URL, allowedPorts)
- **Security** -> `docs/security.md` (trustedProxies, XFF, Token)
- **Support** -> `docs/troubleshooting.md` (1008 Mismatch 一鍵修)
