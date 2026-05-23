**Languages:** [English](OpenAI-Compatibility) · [繁體中文](OpenAI-Compatibility-zh-TW)

# OpenAI 兼容性

Shimmy 实现了 OpenAI Chat Completions API，只需修改一行代码即可将现有应用切换到本地推理。

---

## 一行替换示例

将 `base_url` 从 OpenAI 服务器改为 Shimmy：

```python
from openai import OpenAI

# 替换前：
# client = OpenAI(api_key="sk-...")

# 替换后：
client = OpenAI(base_url="http://127.0.0.1:8080/v1", api_key="not-needed")

response = client.chat.completions.create(
    model="local",
    messages=[{"role": "user", "content": "用一句话解释量子纠缠。"}]
)
print(response.choices[0].message.content)
```

---

## 端点兼容性矩阵

| 端点 | 状态 | 备注 |
|------|------|------|
| `POST /v1/chat/completions` | ✅ 完全支持 | 含流式响应 |
| `GET /v1/models` | ✅ 支持 | 始终返回 `"local"` |
| `POST /v1/completions` | ⚠️ 不支持 | 使用 `/v1/chat/completions` |
| `POST /v1/embeddings` | ❌ 不支持 | 路线图中 |
| `POST /v1/images/generations` | ❌ 不支持 | 超出范围 |
| `POST /v1/audio/transcriptions` | ❌ 不支持 | 超出范围 |

---

## SDK 使用示例

### Python（openai SDK）

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8080/v1", api_key="not-needed")

# 非流式
response = client.chat.completions.create(
    model="local",
    messages=[
        {"role": "system", "content": "你是一位有帮助的编程助手。"},
        {"role": "user", "content": "用 Python 写一个冒泡排序。"}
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

result = llm.invoke("用 3 个要点解释机器学习。")
print(result.content)
```

### curl（非流式）

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "local",
    "messages": [{"role": "user", "content": "你好！"}],
    "max_tokens": 64
  }'
```

### curl（流式）

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "local",
    "messages": [{"role": "user", "content": "写一首关于秋天的诗。"}],
    "max_tokens": 128,
    "stream": true
  }'
```

---

## 工具与 IDE 集成

| 工具 / IDE | 支持状态 | 配置方法 |
|-----------|---------|---------|
| VS Code Copilot | ⚠️ 有限 | 需企业版自定义端点设置 |
| Continue.dev | ✅ 支持 | 在 `config.json` 中设置 `apiBase` 和 `apiKey` |
| Cursor | ✅ 支持 | 在设置中使用自定义 OpenAI 基础 URL |
| Jan | ✅ 支持 | 添加 OpenAI 兼容端点，URL 设为 Shimmy 地址 |
| Open WebUI | ✅ 支持 | 在管理面板中配置 OpenAI API URL |

---

## 与 OpenAI 的差异

使用 Shimmy 与 OpenAI 服务时需注意以下差异：

| 方面 | OpenAI | Shimmy |
|------|--------|--------|
| `model` 字段 | 必须指定有效模型名 | 任意字符串，服务器忽略 |
| API 密钥 | 必须提供有效密钥 | 任意字符串均可（不验证） |
| 函数调用 | 支持 | 不支持 |
| 工具使用 | 支持 | 不支持 |
| 并发请求 | 完全支持 | 串行处理（单模型单 GPU） |
| 响应延迟 | 数据中心级 | 本地 GPU，首次令牌 50-200ms |
| `usage` 字段 | 始终存在 | 始终存在（`prompt_tokens`、`completion_tokens`） |
