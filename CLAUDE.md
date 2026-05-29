# Claude 使用說明

## ⚠️ 檔案路徑格式（最常被我搞錯，請每次回覆前自我檢查一次）

提到檔案時，**只能**用「相對於 workspace 根目錄」的相對路徑（VSCode extension 才點得開）。

Workspace 根目錄 = system prompt 裡的 **Primary working directory**（例如 `c:\Users\wade7\projects`）。

| 情境 | ✅ 正確 | ❌ 錯誤 |
|---|---|---|
| projects 下的子資料夾檔案 | `[slides.md](slidev-demo/slides.md)` | `[slides.md](../slidev-demo/slides.md)` |
| 同上 | `[a.csv](PPA/a.csv)` | `[a.csv](projects/PPA/a.csv)`（含 workspace 名稱） |
| 同上 | `[a.csv](PPA/a.csv)` | `[a.csv](C:\Users\wade7\projects\PPA\a.csv)`（Windows 絕對路徑） |

**自檢規則**：path 開頭出現 `../`、`C:\`、`C:/`、或 workspace 資料夾名（如 `projects/`）= 一律錯。

## 基本原則
1. 回覆請用繁體中文
2. Bash Description 請用繁體中文
3. 任何回覆都不可使用破折號（包含文章整理、程式說明、日常對話等所有情境）

## 操作偏好
- 可以執行的操作（重啟伺服器、清快取、終止程序等）直接執行，不需先問確認
- 只有不可復原的破壞性操作（刪除資料庫、force push 等）才需事先確認

## 家用伺服器（舊筆電）
- SSH：`ssh wade@192.168.0.115`
- 憑證（GitHub、Coolify、Cloudflare）：`~/.claude/credentials/wade-server.md`
- **已部署 API 文件**：`~/.claude/api-docs.md`（同步維護於 Notion）
  - 每次新增、修改、刪除 API（含欄位型別、端點路徑、回傳格式任何變動），**驗證完成後必須立刻**同時更新 `api-docs.md` 與 Notion 頁面，不需等使用者提醒

## Obsidian Vault
- 路徑：`C:\Users\wade7\OneDrive\文件\Obsidian Vault\`（OneDrive 同步，Obsidian Sync 也開著）
- 資料夾結構：`Digest/`（文章影片整理）、`Concepts/`（原子概念）、`People/`（人物）、`MOC/`（主題索引）
- 在對話中提供 vault 內檔案連結時，用 `obsidian://open?vault=Obsidian%20Vault&file=<URL-encoded path>` URI，**不要用本機檔案路徑**（vault 在 OneDrive，VSCode extension 無法跨 workspace 開啟）

## Skills 管理原則
- Skills 安裝後放在 `skills/` 目錄，Claude Code 直接從這裡讀取
- 安裝完成後**不需保留** `repos/` 源碼目錄，可直接刪除
- 若需更新 skill，重新 clone repo 並覆蓋 `skills/` 對應目錄即可

## 網頁擷取優先順序
1. **優先使用 WebFetch**（內建工具，免費無限制）
2. WebFetch 失敗或無法取得內容時，才改用 **Jina** 或 **Firecrawl**

## 爬蟲工具使用規則
- 每次使用 **Firecrawl** 工具後，執行 `curl -s https://api.firecrawl.dev/v1/team/credit-usage -H "Authorization: Bearer $FIRECRAWL_API_KEY"` 並回報剩餘 credits
- 每次使用 **Jina** 工具後，從 response 的 `x-usage-tokens` header 回報本次消耗的 tokens（Jina 無法查詢剩餘餘額）
- 每次使用 **Ahrefs MCP** 工具後，從 response 的 `apiUsageCosts.units-cost-total` 欄位回報本次消耗的 units，並呼叫 `mcp__ahrefs__subscription-info-limits-and-usage` 查詢並回報剩餘額度（該端點免費，不消耗 units）

## n8n MCP 環境規則
- `n8n-local`（`mcp__n8n-local__*`）→ localhost:5678，**測試環境**，預設優先使用
- `n8n-mcp`（`mcp__n8n-mcp__*`）→ n8n.pressplay.cc，**正式環境**
- 使用者未指定時，預設使用 `n8n-local`
- 使用者說「正式」、「上線」、「pressplay」時，改用 `n8n-mcp`

## 已安裝工具總覽
詳見 `~/.claude/TOOLS.md`
