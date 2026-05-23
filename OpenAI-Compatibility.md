**Languages:** [简体中文](OpenAI-Compatibility-zh-CN) · [繁體中文](OpenAI-Compatibility-zh-TW)

# OpenAI Compatibility

Shimmy provides a drop-in replacement for the OpenAI API. Change one line — `base_url` — and your existing code runs locally.

---

## Quick Drop-In

```python
# Before (OpenAI)
from openai import OpenAI
client = OpenAI(api_key="sk-...")

# After (Shimmy — everything else stays the same)
from openai import OpenAI
client = OpenAI(base_url="http://localhost:11435/v1", api_key="unused")
```

---

## Endpoint Compatibility Matrix

| Endpoint | Status | Notes |
|---|---|---|
| `POST /v1/chat/completions` | ✅ Supported | Streaming (SSE) supported |
| `GET /v1/models` | ✅ Supported | Returns locally loaded models |
| `GET /v1/models/:id` | ✅ Supported | Model metadata |
| `POST /v1/completions` | ✅ Supported | Legacy completion surface |
| `POST /v1/embeddings` | ❌ Not supported | Planned |
| `POST /v1/images/*` | ❌ Not supported | Out of scope |
| `POST /v1/audio/*` | ❌ Not supported | Out of scope |
| Tool/function calling | ⚠️ Partial | Check model capability |

---

## SDK Examples

### Python (openai)

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:11435/v1",
    api_key="unused"
)

# Non-streaming
response = client.chat.completions.create(
    model="llama-3.2-1b",
    messages=[
        {"role": "system", "content": "You are a concise assistant."},
        {"role": "user", "content": "What is Rust?"}
    ],
    max_tokens=150
)
print(response.choices[0].message.content)

# Streaming
stream = client.chat.completions.create(
    model="llama-3.2-1b",
    messages=[{"role": "user", "content": "Count to 5."}],
    stream=True
)
for chunk in stream:
    print(chunk.choices[0].delta.content or "", end="", flush=True)
```

### TypeScript / Node.js

```typescript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "http://localhost:11435/v1",
  apiKey: "unused",
});

const response = await client.chat.completions.create({
  model: "llama-3.2-1b",
  messages: [{ role: "user", content: "Hello!" }],
});
console.log(response.choices[0].message.content);
```

### LangChain (Python)

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    base_url="http://localhost:11435/v1",
    api_key="unused",
    model="llama-3.2-1b"
)
result = llm.invoke("Explain async/await in one sentence.")
print(result.content)
```

### curl

```bash
curl -s http://localhost:11435/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama-3.2-1b",
    "stream": false,
    "messages": [
      {"role": "system", "content": "You are a helpful assistant."},
      {"role": "user",   "content": "What year did Rust reach 1.0?"}
    ],
    "max_tokens": 50
  }'
```

### Streaming with curl

```bash
curl -N http://localhost:11435/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama-3.2-1b",
    "stream": true,
    "messages": [{"role": "user", "content": "Tell me a joke."}]
  }'
```

---

## Tool / IDE Integrations

| Tool | Configuration |
|---|---|
| **VSCode Copilot** | `"github.copilot.advanced": {"serverUrl": "http://localhost:11435"}` |
| **Continue.dev** | `"apiBase": "http://localhost:11435/v1"`, provider: `openai` |
| **Cursor** | Custom endpoint: `http://localhost:11435` |
| **Jan** | Custom OpenAI base URL: `http://localhost:11435/v1` |
| **Open WebUI** | OpenAI base URL: `http://localhost:11435/v1` |
| **Anything OpenAI-compatible** | Just change `base_url` / `OPENAI_API_BASE` |

---

## Differences from OpenAI

- Only the endpoints listed above are implemented; all others return 404
- No rate limiting or billing
- `api_key` is accepted but ignored — any string works
- Model names correspond to locally loaded models (see `GET /v1/models`)
- Unknown fields in requests are silently ignored
