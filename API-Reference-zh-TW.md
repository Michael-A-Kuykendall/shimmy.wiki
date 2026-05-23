**Languages:** [English](API-Reference) · [简体中文](API-Reference-zh-CN)

# API 參考

Shimmy 提供相容 OpenAI 的 HTTP API。所有端點均回傳 JSON。

---

## 基礎 URL

```
http://127.0.0.1:8080
```

預設情況下服務綁定在 `127.0.0.1:8080`。埠號和位址可透過 `SHIMMY_PORT` / `SHIMMY_BIND_ADDRESS` 或 CLI 選項設定。

---

## 端點總覽

| 方法 | 路徑 | 說明 |
|------|------|------|
| `POST` | `/v1/chat/completions` | 對話補全（OpenAI 相容） |
| `GET` | `/v1/models` | 列出可用模型 |
| `GET` | `/api/health` | 健康檢查 |
| `GET` | `/api/repro/queue` | 服務就緒探針 |
| `POST` | `/api/generate` | Shimmy 原生生成端點 |

---

## POST /v1/chat/completions

### 請求體

```json
{
  "model": "local",
  "messages": [
    {"role": "system", "content": "你是一位樂於助人的助手。"},
    {"role": "user", "content": "你好！"}
  ],
  "max_tokens": 256,
  "temperature": 0.7,
  "top_p": 0.95,
  "stream": false
}
```

| 欄位 | 類型 | 必要 | 說明 |
|------|------|------|------|
| `model` | string | 是 | 任意字串（伺服器忽略，使用已載入模型） |
| `messages` | array | 是 | 包含 `role` 和 `content` 的訊息陣列 |
| `max_tokens` | integer | 否 | 最大生成令牌數（預設：256） |
| `temperature` | float | 否 | 採樣溫度，0.0 = 貪婪解碼（預設：1.0） |
| `top_p` | float | 否 | Nucleus 採樣機率閾值（預設：1.0） |
| `stream` | boolean | 否 | 是否啟用串流回應（預設：false） |

### 非串流回應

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
        "content": "你好！有什麼我可以幫到你的嗎？"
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

### 串流回應（`"stream": true`）

啟用串流時，回應以 Server-Sent Events（SSE）格式傳送：

```
data: {"id":"chatcmpl-abc123","object":"chat.completion.chunk","choices":[{"delta":{"role":"assistant"},"index":0}]}

data: {"id":"chatcmpl-abc123","object":"chat.completion.chunk","choices":[{"delta":{"content":"你好"},"index":0}]}

data: {"id":"chatcmpl-abc123","object":"chat.completion.chunk","choices":[{"delta":{},"index":0,"finish_reason":"stop"}]}

data: [DONE]
```

---

## GET /v1/models

列出目前載入的模型。

### 回應範例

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

健康檢查端點，回傳服務狀態。

### 回應範例

```json
{
  "status": "ok",
  "model": "Llama-3.2-1B-Instruct-Q4_K_M.gguf",
  "backend": "airframe"
}
```

---

## GET /api/repro/queue

服務就緒探針。服務完全初始化後才會回傳 200。適合用於容器健康檢查和啟動等待邏輯。

```bash
curl http://127.0.0.1:8080/api/repro/queue
```

---

## POST /api/generate

Shimmy 原生生成端點，提供更底層的文字補全介面（無對話模板處理）。

### 請求體

```json
{
  "prompt": "The quick brown fox",
  "max_tokens": 64,
  "temperature": 0.8
}
```

### 回應範例

```json
{
  "text": "jumps over the lazy dog.",
  "tokens_generated": 7,
  "prompt_tokens": 5
}
```

---

## 錯誤回應格式

所有錯誤均回傳標準 OpenAI 相容格式：

```json
{
  "error": {
    "message": "模型尚未就緒，請稍後再試。",
    "type": "server_error",
    "code": 503
  }
}
```

### 常見錯誤碼

| HTTP 狀態碼 | 含義 | 常見原因 |
|------------|------|---------|
| 400 | 請求錯誤 | 請求體格式不正確或缺少必要欄位 |
| 404 | 未找到 | 請求了不存在的端點 |
| 422 | 無法處理的實體 | 參數值無效（如 temperature < 0） |
| 503 | 服務不可用 | 模型仍在載入中 |
| 500 | 伺服器內部錯誤 | 推理失敗，請查看伺服器日誌 |
