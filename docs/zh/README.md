# Context Hub 繁體中文文件

> Coding agent 會幻覺 API、遺忘每次 session 學到的東西。Context Hub 提供策展版本化文件，讓 agent 每次任務都能變得更聰明。

這份文件為不熟悉 Context Hub 的讀者設計，透過結構化的導覽路線，帶你從核心概念到實際操作，全面掌握專案的價值與策略。

## 閱讀路線

```mermaid
graph LR
    A["1. 專案總覽"] --> B["2. 架構概覽"]
    B --> C["3. 核心元件"]
    C --> D["4. 資料流"]
    D --> E["5. 快速上手"]
    E --> F["6. CLI 參考"]

    style A fill:#e3f2fd
    style B fill:#e3f2fd
    style C fill:#e3f2fd
    style D fill:#e3f2fd
    style E fill:#e3f2fd
    style F fill:#e3f2fd
```

| 順序 | 文件 | 說明 | 適合 |
|:---:|------|------|------|
| 1 | [專案總覽與核心價值](overview.md) | 了解問題、解決方案、核心價值 | 所有人 |
| 2 | [架構概覽](architecture.md) | 視覺化系統架構與元件關係 | 開發者 / 貢獻者 |
| 3 | [核心元件深入解析](components.md) | 逐一剖析每個核心模組 | 開發者 / 貢獻者 |
| 4 | [資料流與自我改善迴圈](data-flow.md) | 資料如何流動、回饋如何改善系統 | 所有人 |
| 5 | [快速上手指南](getting-started.md) | 安裝、搜尋、取得文件、開始使用 | 使用者 |
| 6 | [CLI 指令參考](cli-reference.md) | 完整指令與旗標速查表 | 使用者 |

## 術語對照表

| 英文 | 繁體中文 | 說明 |
|------|---------|------|
| Context Hub | Context Hub | 專案名稱，保留英文 |
| Agent | Agent | AI 編碼助手，保留英文 |
| Doc | 文件 | 版本化 API/SDK 參考文件（DOC.md） |
| Skill | 技能 | 行為指令與自動化腳本（SKILL.md） |
| Registry | 註冊表 | 所有條目的索引（registry.json） |
| Cache | 快取 | 本地儲存的遠端資料（~/.chub/） |
| Annotation | 標註 | Agent 附加的本地筆記，跨 session 持久化 |
| Feedback | 回饋 | Agent 的品質評分，傳送給維護者 |
| Entry | 條目 | 單一文件或技能的最小單位 |
| Source | 來源 | 內容信任等級（official / maintainer / community） |
| Frontmatter | Frontmatter | Markdown 檔案開頭的 YAML 元資料區塊 |
| Progressive Disclosure | 漸進式揭露 | 先載入摘要，按需載入完整內容 |
| BM25 | BM25 | 全文搜尋排名演算法 |
| CDN | CDN | 內容分發網路，保留英文 |
| MCP | MCP | Model Context Protocol，Agent 通訊協定 |

## 其他英文文件

以下文件尚未翻譯，可參考英文原版：

- [Content Guide](../content-guide.md) — 如何撰寫與組織內容
- [BYOD Guide](../byod-guide.md) — 自帶文件（Bring Your Own Docs）
- [Private Content](../private-content.md) — 私有內容設定
- [Search Ranking](../features/search-ranking.md) — BM25 搜尋排名機制
- [Agent Annotations](../features/agent-annotations.md) — 標註功能細節
