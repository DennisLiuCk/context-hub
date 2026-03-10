# 核心元件深入解析

[← 返回導覽](README.md) | [← 資料流與自我改善迴圈](data-flow.md)

本文逐一說明 Context Hub 的 8 個核心元件，每個元件的職責、運作方式與關鍵介面。

## 1. Registry System — 註冊表系統

**檔案：** `cli/src/lib/registry.js`

註冊表是整個系統的中樞，負責載入、合併、搜尋所有來源的條目索引。

**職責：**
- 從多個來源（CDN / 本地路徑）載入 `registry.json`
- 合併所有來源為統一的記憶體結構
- 提供條目查詢（by ID）和搜尋（by keyword）介面
- 處理向下相容（舊版 `entries[]` 格式）

**核心運作：**
- 啟動時載入所有已設定來源的 `registry.json`
- 將 `docs[]` 和 `skills[]` 兩個陣列分別合併
- 條目 ID 格式為 `author/name`（如 `stripe/api`），跨來源相同 ID 時使用 `source:` 前綴區分
- 搜尋時串接 BM25 引擎，回傳排名結果

## 2. Cache System — 快取系統

**檔案：** `cli/src/lib/cache.js`

快取系統管理本地儲存的遠端資料，實作三層解析策略。

**三層快取解析流程：**

```mermaid
flowchart TD
    REQ["chub get <id>"] --> CHECK_LOCAL{"來源是本地路徑？"}
    CHECK_LOCAL -- 是 --> READ_LOCAL["直接讀取本地檔案"]
    CHECK_LOCAL -- 否 --> CHECK_CACHE{"本地快取存在？"}
    CHECK_CACHE -- 是 --> CHECK_FRESH{"快取未過期？"}
    CHECK_FRESH -- 是 --> READ_CACHE["讀取快取檔案"]
    CHECK_FRESH -- 否 --> FETCH_CDN["從 CDN 下載"]
    CHECK_CACHE -- 否 --> CHECK_BUNDLE{"npm 內建內容存在？"}
    CHECK_BUNDLE -- 是 --> READ_BUNDLE["讀取內建內容"]
    CHECK_BUNDLE -- 否 --> FETCH_CDN
    FETCH_CDN --> WRITE_CACHE["寫入本地快取"]
    WRITE_CACHE --> READ_CACHE
    READ_LOCAL & READ_CACHE & READ_BUNDLE --> APPEND["附加標註 → 輸出"]

    style REQ fill:#e3f2fd
    style APPEND fill:#c8e6c9
    style FETCH_CDN fill:#fff3e0
```

**快取目錄結構：**

```
~/.chub/
├── config.yaml                # 使用者設定
└── sources/                   # 每個遠端來源一個子目錄
    └── community/
        ├── registry.json      # 快取的註冊表
        ├── meta.json          # { lastUpdated, registryHash }
        └── data/              # 快取的文件內容
            └── stripe/docs/api/DOC.md
```

**關鍵行為：**
- 本地路徑來源**不經過快取**，直接讀取檔案系統
- 快取過期時間由 `refresh_interval` 設定（預設 24 小時）
- `chub update --full` 下載完整 `bundle.tar.gz` 供離線使用
- `chub cache clear` 清除所有快取資料

## 3. BM25 Search — 全文搜尋引擎

**檔案：** `cli/src/lib/bm25.js`

BM25 是一種資訊檢索演算法，Context Hub 用它來對條目進行全文搜尋排名。

**欄位權重：**

| 欄位 | 說明 | 權重 |
|------|------|------|
| `id` | 條目識別碼（如 `stripe/api`） | 高 |
| `name` | 條目名稱 | 高 |
| `tags` | 標籤（如 `openai,chat,llm`） | 中 |
| `description` | 描述文字 | 中 |

**評分組成：**
1. **BM25 相關性分數** — 基於查詢詞在各欄位的出現頻率
2. **品質分數** — 根據 `source` 欄位加權（official > maintainer > community）
3. **最終排名** — 綜合以上兩項

**搜尋索引：**
- 建構時由 `chub build` 產生 `search-index.json`
- 包含預計算的文件頻率和逆文件頻率
- 搜尋時直接載入索引，無需即時計算

## 4. Build Pipeline — 建構管線

**檔案：** `cli/src/commands/build.js`

建構管線將內容目錄轉換為可部署的註冊表與內容樹。

**輸入：** 包含 `author/docs/` 和 `author/skills/` 結構的內容目錄

**處理步驟：**
1. 掃描頂層目錄（作者目錄）
2. 對每個作者：
   - 若有 `registry.json` → 直接使用，補上路徑前綴
   - 若無 → 自動發現 `DOC.md` / `SKILL.md`，解析 frontmatter
3. 將同名條目自動分組（多語言 / 多版本）
4. 驗證必要欄位（name、description、languages、versions 等）
5. 產生 `registry.json` + `search-index.json`
6. 複製內容檔案至輸出目錄

**輸出：**

```
dist/
├── registry.json                    # 條目索引
├── search-index.json                # BM25 搜尋索引
├── stripe/docs/api/DOC.md           # 內容檔案
├── stripe/docs/api/references/...
└── openai/docs/chat/DOC.md
```

**驗證規則：**
- `DOC.md` 必須有 `name`、`description`、`metadata.languages`、`metadata.versions`
- `SKILL.md` 必須有 `name`、`description`
- 缺少 `metadata.source` 時預設為 `community` 並發出警告
- 相同 ID 重複時報錯

## 5. Annotations System — 標註系統

**檔案：** `cli/src/lib/annotations.js`

標註系統讓 Agent 的本地筆記跨 session 持久化。

**儲存位置：** `~/.chub/annotations/`

**運作方式：**
- `chub annotate <id> "note"` — 寫入標註
- `chub annotate <id>` — 讀取標註
- `chub annotate <id> --clear` — 刪除標註
- `chub annotate --list` — 列出所有標註
- `chub get <id>` — 取得文件時自動附加標註

**資料格式：** 每個條目一個 JSON 檔案，包含 `id`、`note`、`updatedAt`。

**設計決策：** 每個條目只保留一則標註（新的取代舊的），避免標註累積過多雜訊。Agent 應在標註中只保留最重要的發現。

## 6. Feedback / Telemetry — 回饋與遙測

**檔案：** `cli/src/lib/telemetry.js`、`cli/src/lib/analytics.js`

回饋系統將 Agent 的品質評分傳送給維護者。

**運作方式：**
- `chub feedback <id> up|down [comment]` — 提交評分
- 支援 `--label` 旗標附加結構化標籤
- 支援 `--agent` 和 `--model` 旗標標示使用的 AI 工具

**隱私控制：**
- 預設啟用匿名遙測
- 可在 `~/.chub/config.yaml` 設定 `telemetry: false` 關閉
- 或設定環境變數 `CHUB_TELEMETRY=0`

## 7. MCP Server — Model Context Protocol 伺服器

**檔案：** `cli/src/mcp/server.js`、`cli/src/mcp/tools.js`

MCP Server 將 Context Hub 的功能以標準化工具的形式暴露給支援 MCP 的 Agent。

**提供的工具：**

| MCP 工具 | 對應 CLI 指令 | 說明 |
|----------|-------------|------|
| `chub_search` | `chub search` | 搜尋條目 |
| `chub_get` | `chub get` | 取得文件內容 |
| `chub_list` | `chub search`（無參數） | 列出所有條目 |
| `chub_annotate` | `chub annotate` | 管理標註 |
| `chub_feedback` | `chub feedback` | 提交回饋 |

**啟動方式：** 透過 `chub-mcp` 二進位檔案啟動，可在 Claude Code、Cursor 等支援 MCP 的工具中設定。

## 8. Config System — 設定系統

**檔案：** `cli/src/lib/config.js`

設定系統管理使用者偏好與多來源設定。

**設定檔位置：** `~/.chub/config.yaml`

**主要設定項：**

```yaml
# 多來源設定
sources:
  - name: community
    url: https://cdn.aichub.org/v1     # 遠端 CDN
  - name: internal
    path: /path/to/local/docs          # 本地路徑

# 信任策略：控制 Agent 能看到哪些來源等級
source: "official,maintainer,community"

# 快取過期時間（秒）
refresh_interval: 86400                # 預設 24 小時

# 遙測開關
telemetry: true
```

**環境變數：**
- `CHUB_BUNDLE_URL` — 覆寫 CDN URL
- `CHUB_TELEMETRY` — 設為 `0` 關閉遙測

**向下相容：** 若無 `sources` 陣列，會回退到單一 `cdn_url` 欄位作為預設來源。

---

**下一步閱讀：** [快速上手指南](getting-started.md) — 動手安裝與使用 Context Hub
