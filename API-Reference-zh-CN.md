**Languages:** [English](API-Reference) · [繁體中文](API-Reference-zh-TW)

# API 参考

Shimmy 提供兼容 OpenAI 的 HTTP API。所有端点均返回 JSON。

---

## 基础 URL

```
http://127.0.0.1:8080
```

默认情况下服务绑定在 `127.0.0.1:8080`。端口和地址可通过 `SHIMMY_PORT` / `SHIMMY_BIND_ADDRESS` 或 CLI 选项配置。

---

## 端点总览

| 方法 | 路径 | 说明 |
|------|------|------|
| `POST` | `/v1/chat/completions` | 聊天补全（OpenAI 兼容） |
| `GET` | `/v1/models` | 列出可用模型 |
| `GET` | `/api/health` | 健康检查 |
| `GET` | `/api/repro/queue` | 服务就绪探针 |
| `POST` | `/api/generate` | Shimmy 原生生成端点 |

---

## POST /v1/chat/completions

### 请求体

```json
{
  "model": "local",
  "messages": [
    {"role": "system", "content": "你是一位乐于助人的助手。"},
    {"role": "user", "content": "你好！"}
  ],
  "max_tokens": 256,
  "temperature": 0.7,
  "top_p": 0.95,
  "stream": false
}
```

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `model` | string | 是 | 任意字符串（服务器忽略，使用已加载模型） |
| `messages` | array | 是 | 包含 `role` 和 `content` 的消息数组 |
| `max_tokens` | integer | 否 | 最大生成令牌数（默认：256） |
| `temperature` | float | 否 | 采样温度，0.0 = 贪心解码（默认：1.0） |
| `top_p` | float | 否 | Nucleus 采样概率阈值（默认：1.0） |
| `stream` | boolean | 否 | 是否启用流式响应（默认：false） |

### 非流式响应

```json
{
  "id": "chatcmpl-abc123",
  "object": "chat.completion",
  "created": 1716000000,
  "model": "local",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "你好！有什么我可以帮到你的吗？"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 24,
    "completion_tokens": 15,
    "total_tokens": 39
  }
}
```

### 流式响应（`"stream": true`）

启用流式时，响应以 Server-Sent Events（SSE）格式发送：

```
data: {"id":"chatcmpl-abc123","object":"chat.completion.chunk","choices":[{"delta":{"role":"assistant"},"index":0}]}

data: {"id":"chatcmpl-abc123","object":"chat.completion.chunk","choices":[{"delta":{"content":"你好"},"index":0}]}

data: {"id":"chatcmpl-abc123","object":"chat.completion.chunk","choices":[{"delta":{},"index":0,"finish_reason":"stop"}]}

data: [DONE]
```

---

## GET /v1/models

列出当前加载的模型。

### 响应示例

```json
{
  "object": "list",
  "data": [
    {
      "id": "local",
      "object": "model",
      "created": 1716000000,
      "owned_by": "shimmy"
    }
  ]
}
```

---

## GET /api/health

健康检查端点，返回服务状态。

### 响应示例

```json
{
  "status": "ok",
  "model": "Llama-3.2-1B-Instruct-Q4_K_M.gguf",
  "backend": "airframe"
}
```

---

## GET /api/repro/queue

服务就绪探针。服务完全初始化后才会返回 200。适合用于容器健康检查和启动等待逻辑。

```bash
curl http://127.0.0.1:8080/api/repro/queue
```

---

## POST /api/generate

Shimmy 原生生成端点，提供更底层的文本补全接口（无聊天模板处理）。

### 请求体

```json
{
  "prompt": "The quick brown fox",
  "max_tokens": 64,
  "temperature": 0.8
}
```

### 响应示例

```json
{
  "text": "jumps over the lazy dog.",
  "tokens_generated": 7,
  "prompt_tokens": 5
}
```

---

## 错误响应格式

所有错误均返回标准 OpenAI 兼容格式：

```json
{
  "error": {
    "message": "模型尚未就绪，请稍后重试。",
    "type": "server_error",
    "code": 503
  }
}
```

### 常见错误码

| HTTP 状态码 | 含义 | 常见原因 |
|------------|------|---------|
| 400 | 请求错误 | 请求体格式不正确或缺少必需字段 |
| 404 | 未找到 | 请求了不存在的端点 |
| 422 | 不可处理的实体 | 参数值无效（如 temperature < 0） |
| 503 | 服务不可用 | 模型仍在加载中 |
| 500 | 服务器内部错误 | 推理失败，请查看服务器日志 |
