**Languages:** [简体中文](API-Reference-zh-CN) · [繁體中文](API-Reference-zh-TW)

# API Reference

Shimmy exposes an OpenAI-compatible HTTP API. Point any OpenAI client at `http://localhost:11435` and it just works.

---

## Base URL

```
http://localhost:11435
```

Default port is `11435`. Override with `SHIMMY_PORT` or `--bind`.

---

## Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/v1/chat/completions` | POST | Chat completion (streaming + non-streaming) |
| `/v1/completions` | POST | Legacy text completion |
| `/v1/models` | GET | List loaded models |
| `/v1/models/:id` | GET | Model metadata |
| `/api/generate` | POST | Simple generate (Shimmy-native) |
| `/api/models` | GET | List models (Shimmy-native) |
| `/api/health` | GET | Health check |

---

## POST /v1/chat/completions

OpenAI Chat Completions API, compatible with all OpenAI SDKs.

**Request:**
```json
{
  "model": "your-model-name",
  "messages": [
    { "role": "system", "content": "You are a helpful assistant." },
    { "role": "user",   "content": "Hello!" }
  ],
  "max_tokens": 100,
  "temperature": 0.7,
  "top_p": 1.0,
  "stream": false
}
```

**Non-streaming response:**
```json
{
  "id": "chatcmpl-...",
  "object": "chat.completion",
  "model": "your-model-name",
  "choices": [{
    "index": 0,
    "message": { "role": "assistant", "content": "Hello! How can I help?" },
    "finish_reason": "stop"
  }],
  "usage": {
    "prompt_tokens": 15,
    "completion_tokens": 8,
    "total_tokens": 23
  }
}
```

**Streaming response** (`"stream": true`): Server-Sent Events

```
data: {"id":"chatcmpl-...","choices":[{"delta":{"content":"Hello"},"index":0}]}

data: {"id":"chatcmpl-...","choices":[{"delta":{"content":"!"},"index":0}]}

data: [DONE]
```

**Supported request fields:**

| Field | Type | Default | Notes |
|---|---|---|---|
| `model` | string | required | Local model name/alias |
| `messages` | array | required | `system`, `user`, `assistant` roles |
| `max_tokens` | int | 100 | Generation length cap |
| `temperature` | float | 0.7 | Sampling temperature (0 = greedy) |
| `top_p` | float | 1.0 | Nucleus sampling |
| `stream` | bool | false | SSE streaming |

---

## GET /v1/models

Lists all currently loaded models.

```bash
curl http://localhost:11435/v1/models
```

```json
{
  "object": "list",
  "data": [{
    "id": "llama-3.2-1b-instruct",
    "object": "model",
    "created": 1700000000,
    "owned_by": "local"
  }]
}
```

---

## GET /api/health

```bash
curl http://localhost:11435/api/health
```

```json
{
  "status": "healthy",
  "models_loaded": 1,
  "memory_usage": "800MB"
}
```

---

## POST /api/generate (Shimmy-native)

Simpler generate endpoint — no message array, just a prompt string.

```bash
curl -X POST http://localhost:11435/api/generate \
  -H "Content-Type: application/json" \
  -d '{
    "model": "your-model",
    "prompt": "The capital of France is",
    "max_tokens": 10,
    "temperature": 0.0
  }'
```

```json
{
  "choices": [{
    "text": " Paris.",
    "index": 0,
    "finish_reason": "stop"
  }],
  "usage": {
    "prompt_tokens": 7,
    "completion_tokens": 3,
    "total_tokens": 10
  }
}
```

---

## Error Responses

```json
{
  "error": {
    "message": "Model 'unknown-model' not found",
    "type": "invalid_request_error",
    "code": "model_not_found"
  }
}
```

Common error codes:

| Code | Meaning |
|---|---|
| `model_not_found` | Model name doesn't match any loaded model |
| `context_length_exceeded` | Prompt exceeds `SHIMMY_MAX_CTX` |
| `server_error` | Inference failed — check logs with `SHIMMY_VERBOSE=1` |
