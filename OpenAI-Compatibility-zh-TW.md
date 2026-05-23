**Languages:** [English](OpenAI-Compatibility) · [简体中文](OpenAI-Compatibility-zh-CN)

# OpenAI 相容性

Shimmy 實作了 OpenAI Chat Completions API，只需修改一行程式碼即可將現有應用程式切換到本地推理。

---

## 一行替換範例

將 `base_url` 從 OpenAI 伺服器改為 Shimmy：

```python
from openai import OpenAI

# 替換前：
# client = OpenAI(api_key="sk-...")

# 替換後：
client = OpenAI(base_url="http://127.0.0.1:8080/v1", api_key="not-needed")

response = client.chat.completions.create(
    model="local",
    messages=[{"role": "user", "content": "用一句話解釋量子糾纏。"}]
)
print(response.choices[0].message.content)
```

---

## 端點相容性矩陣

| 端點 | 狀態 | 備註 |
|------|------|------|
| `POST /v1/chat/completions` | ✅ 完整支援 | 含串流回應 |
| `GET /v1/models` | ✅ 支援 | 始終回傳 `"local"` |
| `POST /v1/completions` | ⚠️ 不支援 | 請使用 `/v1/chat/completions` |
| `POST /v1/embeddings` | ❌ 不支援 | 路線圖中 |
| `POST /v1/images/generations` | ❌ 不支援 | 超出範圍 |
| `POST /v1/audio/transcriptions` | ❌ 不支援 | 超出範圍 |

---

## SDK 使用範例

### Python（openai SDK）

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8080/v1", api_key="not-needed")

# 非串流
response = client.chat.completions.create(
    model="local",
    messages=[
        {"role": "system", "content": "你是一位有幫助的程式設計助手。"},
        {"role": "user", "content": "用 Python 寫一個氣泡排序。"}
    ],
    max_tokens=512,
    temperature=0.2
)
print(response.choices[0].message.content)
```

### TypeScript / Node.js

```typescript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "http://127.0.0.1:8080/v1",
  apiKey: "not-needed",
});

const response = await client.chat.completions.create({
  model: "local",
  messages: [{ role: "user", content: "Hello!" }],
});

console.log(response.choices[0].message.content);
```

### LangChain（Python）

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    base_url="http://127.0.0.1:8080/v1",
    api_key="not-needed",
    model="local",
)

result = llm.invoke("用 3 個要點解釋機器學習。")
print(result.content)
```

### curl（非串流）

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "local",
    "messages": [{"role": "user", "content": "你好！"}],
    "max_tokens": 64
  }'
```

### curl（串流）

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "local",
    "messages": [{"role": "user", "content": "寫一首關於秋天的詩。"}],
    "max_tokens": 128,
    "stream": true
  }'
```

---

## 工具與 IDE 整合

| 工具 / IDE | 支援狀態 | 設定方式 |
|-----------|---------|---------|
| VS Code Copilot | ⚠️ 有限 | 需企業版自訂端點設定 |
| Continue.dev | ✅ 支援 | 在 `config.json` 中設定 `apiBase` 和 `apiKey` |
| Cursor | ✅ 支援 | 在設定中使用自訂 OpenAI 基礎 URL |
| Jan | ✅ 支援 | 新增 OpenAI 相容端點，URL 設為 Shimmy 位址 |
| Open WebUI | ✅ 支援 | 在管理面板中設定 OpenAI API URL |

---

## 與 OpenAI 的差異

使用 Shimmy 與 OpenAI 服務時需注意以下差異：

| 方面 | OpenAI | Shimmy |
|------|--------|--------|
| `model` 欄位 | 必須指定有效模型名稱 | 任意字串，伺服器忽略 |
| API 金鑰 | 必須提供有效金鑰 | 任意字串均可（不驗證） |
| 函式呼叫 | 支援 | 不支援 |
| 工具使用 | 支援 | 不支援 |
| 並發請求 | 完整支援 | 序列處理（單模型單 GPU） |
| 回應延遲 | 資料中心級 | 本地 GPU，首次令牌 50-200ms |
| `usage` 欄位 | 始終存在 | 始終存在（`prompt_tokens`、`completion_tokens`） |
