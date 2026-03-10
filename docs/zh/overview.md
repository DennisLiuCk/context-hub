# 專案總覽與核心價值

[← 返回導覽](README.md)

## 問題：為什麼需要 Context Hub？

AI coding agent 面臨兩個根本問題：

1. **API 幻覺** — LLM 的訓練資料有截止日期，無法即時反映 API 的最新變更。Agent 會自信地產出根本不存在的函式呼叫、過時的參數、錯誤的回應格式。
2. **知識遺失** — Agent 在一次 session 中發現的技巧、踩過的坑，session 結束就消失了。下次遇到同樣的問題，又得從頭來過。

```
  沒有 Context Hub                          有 Context Hub
  ───────────────                          ─────────────────
  搜尋網路                                  取得策展文件
  結果雜亂                                  程式碼更可能正確
  程式碼出錯                                Agent 記下落差/技巧
  花時間修正                                ↗ 下次 session 更聰明
  知識遺忘
  ↻ 下次 session 重來
```

## 解決方案

Context Hub 是一個為 **AI coding agent** 設計的 CLI 工具與 MCP 伺服器，提供：

- **策展版本化文件** — 由維護者編寫、品質把關的 API/SDK 文件
- **本地標註記憶** — Agent 的筆記跨 session 持久化
- **回饋改善迴圈** — 品質評分回傳給維護者，讓文件持續進化

```mermaid
graph TB
    Problem["問題：API 幻覺與知識遺失"]
    Solution["Context Hub"]
    V1["策展版本化文件"]
    V2["本地標註記憶"]
    V3["回饋改善迴圈"]
    V4["多來源整合"]
    V5["漸進式揭露"]
    V6["Agent 原生介面"]
    Result["結果：Agent 寫出正確程式碼，且持續進步"]

    Problem --> Solution
    Solution --> V1 & V2 & V3
    Solution --> V4 & V5 & V6
    V1 & V2 & V3 --> Result
    V4 & V5 & V6 --> Result

    style Problem fill:#ffcdd2
    style Result fill:#c8e6c9
    style Solution fill:#e3f2fd
```

## 六大核心價值

### 1. 解決 API 幻覺

Agent 不再靠訓練資料猜測 API，而是取得當前版本的正式文件。每份文件都標註對應的 SDK 版本號（如 `openai@1.52.0`），確保 agent 讀到的內容與實際 API 匹配。

### 2. 版本化與多語言支援

同一 API 可以有多個語言變體（Python / JavaScript / TypeScript）和多個版本。Agent 用 `--lang py` 和 `--version 1.52.0` 精確取得需要的版本。

### 3. 自我改善

- **標註（Annotation）** — Agent 在本地記下發現的技巧或問題，下次自動附加
- **回饋（Feedback）** — Agent 對文件評分（up/down），維護者據此改善內容

### 4. 多來源整合

支援同時使用公開 CDN 與私有本地文件。企業可以將內部 API 文件與社群文件合併在同一搜尋介面中。

### 5. 漸進式揭露

避免一次載入 50K token 的完整文件浪費 context。每份文件有一個精簡入口點（DOC.md），Agent 先讀摘要，再按需取得參考檔案。

### 6. Agent 原生介面

- **CLI** — `chub search` / `chub get` 直接在終端使用
- **MCP Server** — 透過 Model Context Protocol 與 Claude Code、Cursor 等工具整合
- **Agent Skills** — 可安裝為持久技能，Agent 自動發現並使用

## 內容類型：Docs vs Skills

|  | Docs（文件） | Skills（技能） |
|---|---|---|
| 目的 | 參考知識 —「要知道什麼」 | 行為指令 —「要怎麼做」 |
| 大小 | 大（10K–50K+ tokens） | 小（<500 行入口點） |
| 生命週期 | 暫時性，按任務取得 | 可持久安裝至 agent |
| 發現方式 | Agent 主動搜尋與取得 | Agent 從檔案系統自動發現 |
| 安裝位置 | `.context/` 或任意檔案 | `.claude/skills/`、`.cursor/skills/` 等 |
| 語言/版本 | 有（多語言、多版本） | 無（通常語言無關） |

## 信任來源

每個條目都有 `source` 欄位，標示內容的信任等級：

| Source | 說明 |
|--------|------|
| `official` | 由 API/SDK 官方作者提供 |
| `maintainer` | 由 Context Hub 維護團隊撰寫 |
| `community` | 由社群貢獻者提交 |

使用者可在 `~/.chub/config.yaml` 中控制 agent 能看到哪些來源，例如企業可限制只看 `official` 和 `maintainer`。

---

**下一步閱讀：** [架構概覽](architecture.md) — 從全局視角看系統如何組織
