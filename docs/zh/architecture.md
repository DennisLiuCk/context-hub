# 架構概覽

[← 返回導覽](README.md) | [← 專案總覽](overview.md)

本文以圖表為主，從全局到局部呈現 Context Hub 的系統架構。

## 五層系統架構

Context Hub 由五個層次組成，從底層的內容到頂層的 Agent 互動：

```mermaid
graph TB
    subgraph AgentLayer["Agent 層"]
        direction LR
        MCP["MCP Server<br/><code>chub-mcp</code>"]
        CLI_CMD["CLI 指令<br/><code>chub search/get/...</code>"]
        SKILL_DIR["Agent Skills<br/><code>.claude/skills/</code>"]
    end

    subgraph CLILayer["CLI 核心層"]
        direction LR
        REG["registry.js<br/>註冊表管理"]
        CACHE["cache.js<br/>快取管理"]
        BM25["bm25.js<br/>全文搜尋"]
        ANNO["annotations.js<br/>標註管理"]
        CONFIG["config.js<br/>設定管理"]
    end

    subgraph DistLayer["分發層"]
        direction LR
        CDN["CDN 遠端來源<br/><code>cdn.aichub.org</code>"]
        LOCAL["本地路徑來源<br/><code>/path/to/docs</code>"]
        BUNDLE["內建內容<br/><code>npm 套件</code>"]
    end

    subgraph BuildLayer["建構層"]
        direction LR
        BUILD_CMD["chub build"]
        REGISTRY_JSON["registry.json"]
        SEARCH_IDX["search-index.json"]
    end

    subgraph ContentLayer["內容層"]
        direction LR
        DOC["DOC.md<br/>版本化文件"]
        SKILL["SKILL.md<br/>行為技能"]
        REF["references/<br/>參考檔案"]
    end

    ContentLayer --> BuildLayer
    BuildLayer --> DistLayer
    DistLayer --> CLILayer
    CLILayer --> AgentLayer

    style ContentLayer fill:#fff3e0
    style BuildLayer fill:#e8f5e9
    style DistLayer fill:#e3f2fd
    style CLILayer fill:#f3e5f5
    style AgentLayer fill:#fce4ec
```

### 各層職責

| 層次 | 職責 | 關鍵檔案/元件 |
|------|------|---------------|
| **內容層** | 存放原始 Markdown 文件與 YAML frontmatter | `DOC.md`、`SKILL.md`、`references/` |
| **建構層** | 掃描內容目錄，解析 frontmatter，產生索引 | `cli/src/commands/build.js` |
| **分發層** | 提供內容給 CLI 取用（CDN / 本地 / 內建） | CDN 伺服器、本地檔案系統 |
| **CLI 核心層** | 註冊表管理、快取、搜尋、標註等核心邏輯 | `cli/src/lib/*.js` |
| **Agent 層** | Agent 透過 CLI 指令或 MCP 工具取得文件 | `cli/src/commands/*.js`、`cli/src/mcp/` |

## 多來源合併架構

Context Hub 支援同時使用多個來源。所有來源的註冊表在 CLI 中合併為統一視圖：

```mermaid
graph LR
    S1["community<br/>CDN 公開來源"]
    S2["internal<br/>本地私有文件"]
    S3["team<br/>團隊 CDN"]

    MERGE["Registry 合併引擎<br/><code>registry.js</code>"]

    UNIFIED["統一註冊表"]
    SEARCH["統一搜尋"]
    GET["統一取得"]

    S1 --> MERGE
    S2 --> MERGE
    S3 --> MERGE
    MERGE --> UNIFIED
    UNIFIED --> SEARCH
    UNIFIED --> GET

    style MERGE fill:#e3f2fd
    style UNIFIED fill:#c8e6c9
```

**衝突處理：** 當多個來源定義相同 ID 時，使用 `source:` 前綴區分：

```bash
chub get internal:openai/chat    # 取得內部版本
chub get community:openai/chat   # 取得社群版本
```

## 模組依賴關係

以下圖表展示 CLI 程式碼中各模組的依賴關係：

```mermaid
graph TD
    index["index.js<br/>CLI 入口點"]

    index --> search["search.js<br/>搜尋指令"]
    index --> get["get.js<br/>取得指令"]
    index --> build["build.js<br/>建構指令"]
    index --> update["update.js<br/>更新指令"]
    index --> cache_cmd["cache.js<br/>快取指令"]
    index --> annotate["annotate.js<br/>標註指令"]
    index --> feedback_cmd["feedback.js<br/>回饋指令"]

    search --> registry & bm25 & output
    get --> registry & cache & annotations & output & normalize
    build --> frontmatter
    update --> cache & config
    cache_cmd --> cache
    annotate --> annotations
    feedback_cmd --> telemetry & analytics

    registry["registry.js<br/>註冊表"] --> config["config.js<br/>設定"]
    cache["cache.js<br/>快取"] --> config
    annotations["annotations.js<br/>標註"]
    bm25["bm25.js<br/>搜尋引擎"]
    output["output.js<br/>輸出格式化"]
    normalize["normalize.js<br/>語言標準化"]
    frontmatter["frontmatter.js<br/>YAML 解析"]
    telemetry["telemetry.js<br/>遙測"]
    analytics["analytics.js<br/>分析"]

    style index fill:#e3f2fd
    style registry fill:#f3e5f5
    style cache fill:#f3e5f5
    style bm25 fill:#f3e5f5
    style config fill:#fff3e0
```

### 關鍵依賴路徑

- **搜尋路徑：** `index → search → registry → config`（再加上 `bm25` 做全文搜尋）
- **取得路徑：** `index → get → registry + cache + annotations`（三個核心模組協作）
- **建構路徑：** `index → build → frontmatter`（獨立於 CLI 核心層）
- **共用基礎：** `config.js` 是 `registry.js` 和 `cache.js` 的共同依賴

---

**下一步閱讀：** [核心元件深入解析](components.md) — 逐一了解每個核心模組的職責
