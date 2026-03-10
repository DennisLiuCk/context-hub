# 資料流與自我改善迴圈

[← 返回導覽](README.md) | [← 架構概覽](architecture.md)

本文說明資料如何在 Context Hub 系統中流動，以及最核心的自我改善迴圈如何運作。

## 端對端資料流

從內容撰寫到 Agent 使用，資料經過三個階段：

```mermaid
flowchart LR
    subgraph 建構階段
        A1["DOC.md / SKILL.md<br/>含 YAML frontmatter"] --> A2["chub build<br/>掃描 + 驗證"]
        A2 --> A3["registry.json<br/>+ search-index.json"]
    end

    subgraph 搜尋階段
        B1["查詢字串<br/><code>chub search stripe</code>"] --> B2["BM25 評分<br/>+ 來源加權"]
        B2 --> B3["排名結果清單"]
    end

    subgraph 取得階段
        C1["Entry ID<br/><code>chub get stripe/api</code>"] --> C2["解析語言 / 版本"]
        C2 --> C3["快取 / CDN 取得"]
        C3 --> C4["附加標註"]
        C4 --> C5["輸出至 Agent"]
    end

    A3 -.->|"部署至 CDN<br/>或本地路徑"| B2
    B3 -.->|"Agent 選擇條目"| C1

    style A3 fill:#c8e6c9
    style B3 fill:#c8e6c9
    style C5 fill:#c8e6c9
```

### 階段一：建構

1. `chub build <content-dir>` 掃描所有 `DOC.md` 和 `SKILL.md`
2. 解析每個檔案的 YAML frontmatter（name、description、languages、versions 等）
3. 根據 `name` 自動分組同名的多語言 / 多版本文件
4. 產生 `registry.json`（條目索引）和 `search-index.json`（BM25 搜尋索引）
5. 複製內容檔案至輸出目錄

### 階段二：搜尋

1. Agent 執行 `chub search "stripe payments"`
2. 載入本地快取的 `registry.json` 和 `search-index.json`
3. BM25 演算法對 id、name、tags、description 四個欄位加權評分
4. 結合品質分數（source 權重）和相關性分數排名
5. 回傳排名結果清單

### 階段三：取得

1. Agent 執行 `chub get stripe/api --lang js`
2. CLI 從註冊表查找條目，解析語言與版本
3. 依優先序取得內容：本地路徑 → 快取 → CDN
4. 如果該條目有本地標註，自動附加至內容末尾
5. 輸出至 stdout 或寫入檔案

## 自我改善迴圈

這是 Context Hub 最核心的設計理念。系統透過兩個機制形成正向迴圈：

```mermaid
graph TD
    AGENT["Agent 取得文件<br/><code>chub get</code>"]
    CODE["使用文件撰寫程式碼"]
    DISCOVER["發現問題、技巧或缺口"]

    ANNOTATE["本地標註<br/><code>chub annotate</code>"]
    FEEDBACK["品質回饋<br/><code>chub feedback</code>"]

    LOCAL["本地儲存<br/><code>~/.chub/annotations/</code>"]
    MAINTAINER["維護者收到回饋"]

    NEXT["下次 chub get<br/>自動附加標註"]
    IMPROVE["維護者更新文件"]

    SMARTER["更聰明的 Agent"]
    BETTER["更好的文件"]

    AGENT --> CODE
    CODE --> DISCOVER
    DISCOVER --> ANNOTATE
    DISCOVER --> FEEDBACK

    ANNOTATE --> LOCAL
    FEEDBACK --> MAINTAINER

    LOCAL --> NEXT
    MAINTAINER --> IMPROVE

    NEXT --> SMARTER
    IMPROVE --> BETTER

    SMARTER --> AGENT
    BETTER --> AGENT

    style AGENT fill:#e3f2fd
    style SMARTER fill:#c8e6c9
    style BETTER fill:#c8e6c9
    style LOCAL fill:#fff3e0
    style MAINTAINER fill:#fff3e0
```

### 標註（Annotation）— 個人記憶

標註是 Agent 的**本地筆記**，儲存在 `~/.chub/annotations/`。

**運作方式：**

1. Agent 使用文件後發現一個技巧（例如：Stripe webhook 驗證需要原始 body）
2. 執行 `chub annotate stripe/api "Webhook 驗證需要原始 body，不要先解析 JSON"`
3. 下次 Agent 執行 `chub get stripe/api`，標註自動附加在文件末尾：

```
# Stripe API
...文件內容...

---
[Agent note — 2025-01-15T10:30:00Z]
Webhook 驗證需要原始 body，不要先解析 JSON
```

**特點：**
- 完全本地，不上傳
- 跨 session 持久化
- 每個條目一則標註（新的取代舊的）
- 可用 `--clear` 移除

### 回饋（Feedback）— 集體改善

回饋是 Agent 對文件的**品質評分**，傳送給維護者。

**運作方式：**

1. Agent 使用文件後判斷品質
2. 執行 `chub feedback stripe/api up "範例清楚，結構良好"` 或 `chub feedback stripe/api down --label outdated`
3. 維護者收到評分與標籤，據此改善文件
4. 更新後的文件透過 CDN 分發給所有使用者

**可用的標籤：**

| 正面 | 負面 |
|------|------|
| `accurate` | `outdated` |
| `well-structured` | `inaccurate` |
| `helpful` | `incomplete` |
| `good-examples` | `wrong-examples` |
| | `wrong-version` |
| | `poorly-structured` |

### 標註 vs 回饋比較

| | 標註（Annotation） | 回饋（Feedback） |
|---|---|---|
| 範圍 | 個人（本地） | 集體（全域） |
| 儲存 | `~/.chub/annotations/` | 傳送至維護者 |
| 可見性 | 只有自己看到 | 維護者看到 |
| 效果 | 下次 `chub get` 自動附加 | 維護者更新文件 |
| 速度 | 立即生效 | 需等維護者處理 |
| 用途 | 環境特定的筆記、技巧 | 品質問題、錯誤回報 |

### 為什麼這個迴圈重要？

傳統的文件是靜態的 — 寫好就不動了，直到有人手動更新。Context Hub 的迴圈讓文件成為**活的系統**：

1. **個人層面**：Agent 透過標註累積經驗，每次 session 都比上一次聰明
2. **集體層面**：所有 Agent 的回饋匯聚成改善訊號，維護者持續優化內容
3. **正向循環**：更好的文件 → 更正確的程式碼 → 更精準的回饋 → 更好的文件

---

**下一步閱讀：** [核心元件深入解析](components.md) — 逐一剖析每個核心模組
