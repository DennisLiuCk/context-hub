# 快速上手指南

[← 返回導覽](README.md) | [← 核心元件](components.md)

本文帶你從安裝到實際使用 Context Hub，step by step。

## 使用流程總覽

```mermaid
flowchart LR
    A["安裝 chub"] --> B["搜尋文件"]
    B --> C["取得文件"]
    C --> D["Agent 使用"]
    D --> E["標註心得"]
    E --> F["下次更聰明"]
    F -.-> C

    style A fill:#e3f2fd
    style F fill:#c8e6c9
```

## 1. 安裝

```bash
npm install -g @aisuite/chub
```

確認安裝成功：

```bash
chub --version
chub --help
```

## 2. 搜尋文件

```bash
# 列出所有可用條目
chub search

# 搜尋特定主題
chub search "stripe payments"

# 依標籤過濾
chub search --tags openai

# 查看特定條目的詳細資訊
chub search stripe/api
```

搜尋結果會顯示每個條目的 ID、類型（`[doc]` 或 `[skill]`）、描述和可用語言。

## 3. 取得文件

```bash
# 取得文件（自動推斷語言，若只有一種）
chub get stripe/api

# 指定語言
chub get openai/chat --lang py

# 指定版本
chub get openai/chat --lang js --version 1.52.0

# 同時取得多份文件
chub get stripe/api openai/chat --lang js

# 儲存至檔案
chub get stripe/api -o .context/stripe.md

# 取得完整內容（含所有參考檔案）
chub get stripe/api --full -o .context/stripe/
```

### 漸進式取得

第一次取得只會載入入口點（DOC.md）。若有額外的參考檔案，末尾會提示：

```
---
Additional files available (use --file to fetch):
  references/advanced.md
  references/errors.md
Example: chub get acme/widgets --file references/advanced.md
```

按需取得特定參考檔案：

```bash
chub get acme/widgets --file references/advanced.md
```

## 4. 設定為 Agent Skill

讓你的 Agent 自動使用 Context Hub，最有效的方式是安裝為 Agent Skill。

### Claude Code

```bash
# 建立技能目錄
mkdir -p ~/.claude/skills/get-api-docs

# 複製內建的 SKILL.md
cp $(npm root -g)/@aisuite/chub/skills/get-api-docs/SKILL.md ~/.claude/skills/get-api-docs/
```

或者直接提示 Agent：

> 「使用 CLI 指令 chub 取得最新的 API 文件。執行 `chub help` 了解用法。」

### 其他 Agent

對於 Cursor、Codex 等支援 MCP 的工具，可設定 MCP Server：

```json
{
  "mcpServers": {
    "context-hub": {
      "command": "chub-mcp"
    }
  }
}
```

## 5. 設定多來源

如果你有內部私有文件，可以在設定檔中加入本地來源。

建立設定檔 `~/.chub/config.yaml`：

```yaml
sources:
  # 公開社群來源
  - name: community
    url: https://cdn.aichub.org/v1

  # 內部團隊文件（chub build 的輸出目錄）
  - name: internal
    path: /path/to/internal-docs/dist

# 信任策略：Agent 只看到這些來源等級
source: "official,maintainer,community"

# 快取過期時間（預設 24 小時）
refresh_interval: 86400
```

設定完成後，`chub search` 和 `chub get` 會自動涵蓋所有來源。

## 6. 使用標註

當 Agent 發現文件中沒提到的技巧或注意事項：

```bash
# 新增標註
chub annotate stripe/api "Webhook 驗證需要原始 body，不要先解析 JSON"

# 查看現有標註
chub annotate stripe/api

# 更新標註（取代舊的）
chub annotate stripe/api "v2 API: 改用新的 webhook 端點"

# 刪除標註
chub annotate stripe/api --clear

# 列出所有標註
chub annotate --list
```

下次 `chub get stripe/api` 時，標註會自動出現在文件末尾。

## 7. 提供回饋

幫助維護者改善文件品質：

```bash
# 按讚
chub feedback stripe/api up "範例清楚，結構良好"

# 踩
chub feedback openai/chat down --label outdated --label wrong-examples
```

## 8. 建構自己的文件

想為內部 API 建立文件？請參考 [Content Guide（英文）](../content-guide.md)。

快速步驟：

```bash
# 建立內容目錄結構
mkdir -p my-docs/mycompany/docs/internal-api

# 編寫 DOC.md（含 YAML frontmatter）
# 建構註冊表
chub build my-docs/ -o my-docs/dist/

# 在設定中加入本地來源
# ~/.chub/config.yaml → sources → path: /path/to/my-docs/dist
```

---

**下一步閱讀：** [CLI 指令參考](cli-reference.md) — 完整指令與旗標速查
