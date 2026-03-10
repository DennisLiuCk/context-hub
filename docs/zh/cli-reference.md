# CLI 指令參考

[← 返回導覽](README.md) | [← 快速上手](getting-started.md)

## 全域旗標

| 旗標 | 說明 |
|------|------|
| `--json` | 結構化 JSON 輸出（適合 Agent 與管線操作） |
| `--version` | 顯示 CLI 版本 |
| `--help` | 顯示幫助資訊 |

---

## chub search [query]

搜尋文件與技能。不帶參數時列出所有條目。

| 旗標 | 說明 |
|------|------|
| `--tags <csv>` | 依標籤過濾（逗號分隔） |
| `--lang <language>` | 依語言過濾 |
| `--limit <n>` | 最大結果數（預設 20） |

```bash
chub search                          # 列出所有條目
chub search "stripe"                 # 模糊搜尋
chub search stripe/payments          # 精確 ID 查詢 → 顯示完整詳情
chub search --tags automation        # 依標籤過濾
chub search --lang python            # 依語言過濾
```

**精確 ID 匹配**回傳完整條目詳情（版本、語言、檔案清單）。**模糊搜尋**回傳依相關性排名的結果清單。

---

## chub get \<ids...\>

取得一個或多個文件 / 技能。自動偵測類型（doc / skill），單語言時自動推斷語言。

| 旗標 | 說明 |
|------|------|
| `--lang <language>` | 語言變體（js、py、ts 等） |
| `--version <version>` | 指定版本 |
| `--full` | 取得所有檔案（不只入口點） |
| `--file <paths>` | 取得特定參考檔案（逗號分隔） |
| `-o, --output <path>` | 寫入檔案或目錄 |

```bash
chub get stripe/api                  # 單一文件（自動推斷語言）
chub get openai/chat --lang py       # 指定語言
chub get openai/chat --version 1.52.0  # 指定版本
chub get stripe/api openai/chat      # 同時取得多份
chub get stripe/api -o .context/     # 儲存至目錄
chub get stripe/api --full           # 取得完整內容
chub get acme/widgets --file references/advanced.md  # 取得特定參考檔案
```

### 輸出模式

| 模式 | 說明 |
|------|------|
| 預設 | 人類可讀的彩色終端輸出 |
| `--json` | 結構化 JSON（無色碼） |
| `-o <file>` | 寫入指定檔案 |
| `-o <dir>/` | 多條目時各自寫入獨立檔案 |
| `--full -o <dir>` | 保留目錄結構寫入 |

### 多語言處理

- 條目只有一種語言 → 自動選擇，不需 `--lang`
- 條目有多種語言但未指定 `--lang` → 列出可用語言並要求選擇
- `--lang` 和 `--version` 對技能（skill）類型靜默忽略

---

## chub annotate [id] [note]

管理本地標註。詳見 [資料流與自我改善迴圈](data-flow.md)。

| 旗標 | 說明 |
|------|------|
| `--clear` | 刪除指定條目的標註 |
| `--list` | 列出所有標註 |

```bash
chub annotate stripe/api "使用冪等鍵處理 POST 請求"   # 新增標註
chub annotate stripe/api                              # 查看現有標註
chub annotate stripe/api "更新的筆記"                  # 取代標註
chub annotate stripe/api --clear                      # 刪除標註
chub annotate --list                                  # 列出所有標註
```

---

## chub feedback [id] [rating] [comment]

對文件或技能提交品質評分。回饋會傳送給維護者。

| 旗標 | 說明 |
|------|------|
| `--label <label>` | 回饋標籤（可重複使用） |
| `--lang <language>` | 語言變體 |
| `--file <file>` | 指定條目中的特定檔案 |
| `--agent <name>` | AI 工具名稱 |
| `--model <model>` | LLM 模型名稱 |
| `--status` | 顯示遙測狀態 |

**可用標籤：**

| 正面 | 負面 |
|------|------|
| `accurate` | `outdated` |
| `well-structured` | `inaccurate` |
| `helpful` | `incomplete` |
| `good-examples` | `wrong-examples` |
| | `wrong-version` |
| | `poorly-structured` |

```bash
chub feedback stripe/api up "範例清楚"                 # 正面評分
chub feedback openai/chat down --label outdated        # 負面評分 + 標籤
chub feedback stripe/api up --agent claude --model opus  # 附帶 Agent 資訊
```

---

## chub update

從遠端來源下載或重新整理快取的註冊表。

| 旗標 | 說明 |
|------|------|
| `--force` | 強制重新下載（即使快取未過期） |
| `--full` | 下載完整內容套件（供離線使用） |

```bash
chub update                          # 重新整理註冊表
chub update --force                  # 強制更新
chub update --full                   # 下載完整套件
```

---

## chub cache status|clear

管理本地快取。

```bash
chub cache status                    # 顯示快取資訊（來源、大小、最後更新）
chub cache clear                     # 清除快取（會要求確認）
chub cache clear --force             # 強制清除（跳過確認）
```

---

## chub build \<content-dir\>

從內容目錄建構註冊表。詳見 [Content Guide（英文）](../content-guide.md)。

| 旗標 | 說明 |
|------|------|
| `-o, --output <path>` | 輸出目錄（預設 `<content-dir>/dist`） |
| `--base-url <url>` | 設定遠端服務的 Base URL |
| `--validate-only` | 只驗證內容，不建構 |

```bash
chub build my-content/                           # 建構至 my-content/dist/
chub build my-content/ -o dist/                  # 自訂輸出目錄
chub build my-content/ --validate-only           # 只驗證
chub build my-content/ --base-url https://cdn.example.com/v1  # 設定 CDN URL
```

---

## 管線模式（Piping Patterns）

適合 Agent 自動化的常用管線：

```bash
# 搜尋 → 取得第一個結果的 ID
chub search "stripe" --json | jq -r '.results[0].id'

# 完整管線：搜尋 → 選擇 → 取得 → 寫入檔案
ID=$(chub search "stripe payments" --json | jq -r '.results[0].id')
chub get "$ID" --lang js -o .context/stripe.md

# 取得前 3 個搜尋結果
chub search "stripe" --json | jq -r '.results[:3][].id' | xargs chub get -o .context/

# 查看可用的參考檔案
chub get acme/widgets --json | jq '.additionalFiles'

# 安裝技能至 Claude Code
chub get pw-community/login-flows -o .claude/skills/login-flows/SKILL.md

# 安裝技能（含所有附屬檔案）
chub get pw-community/login-flows --full -o .claude/skills/login-flows/

# 多來源區分
chub get internal:openai/chat
```

---

## 設定檔參考

設定檔位置：`~/.chub/config.yaml`

```yaml
# 來源設定（可多個）
sources:
  - name: community                        # 來源名稱
    url: https://cdn.aichub.org/v1         # 遠端 CDN
  - name: internal                         # 來源名稱
    path: /path/to/local/docs              # 本地路徑

# 信任策略
source: "official,maintainer,community"

# 快取過期時間（秒），預設 86400（24 小時）
refresh_interval: 86400

# 匿名遙測（預設開啟）
telemetry: true

# 遙測端點
telemetry_url: https://api.aichub.org/v1
```

### 環境變數

| 變數 | 說明 |
|------|------|
| `CHUB_BUNDLE_URL` | 覆寫 CDN URL |
| `CHUB_TELEMETRY` | 設為 `0` 關閉遙測 |
