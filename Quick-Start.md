**Languages:** [简体中文](Quick-Start-zh-CN) · [繁體中文](Quick-Start-zh-TW)

# Quick Start

Get Shimmy running in 30 seconds.

---

## 1. Download a Pre-Built Binary

Pick your platform — GPU detection is automatic via WebGPU (wgpu):

```bash
# Windows x64
curl -L https://github.com/Michael-A-Kuykendall/shimmy-private/releases/latest/download/shimmy-windows-x86_64.exe -o shimmy.exe

# Linux x86_64
curl -L https://github.com/Michael-A-Kuykendall/shimmy-private/releases/latest/download/shimmy-linux-x86_64 -o shimmy && chmod +x shimmy

# macOS Apple Silicon (ARM64)
curl -L https://github.com/Michael-A-Kuykendall/shimmy-private/releases/latest/download/shimmy-macos-arm64 -o shimmy && chmod +x shimmy

# macOS Intel
curl -L https://github.com/Michael-A-Kuykendall/shimmy-private/releases/latest/download/shimmy-macos-intel -o shimmy && chmod +x shimmy

# Linux ARM64
curl -L https://github.com/Michael-A-Kuykendall/shimmy-private/releases/latest/download/shimmy-linux-aarch64 -o shimmy && chmod +x shimmy
```

---

## 2. Get a Model

Place any `.gguf` file in one of these locations:

- `./models/your-model.gguf`
- Set `SHIMMY_BASE_GGUF=/absolute/path/to/model.gguf`
- Or in `~/.cache/huggingface/hub/` — Shimmy auto-discovers HuggingFace cache

**No model yet?** Try [Llama-3.2-1B-Instruct Q4_K_M](https://huggingface.co/bartowski/Llama-3.2-1B-Instruct-GGUF) (~770 MB).

---

## 3. Start Shimmy

```bash
./shimmy serve
```

Shimmy is now running on `http://localhost:11435`.

---

## 4. Connect Your Tools

**Any OpenAI SDK — zero code changes:**
```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:11435/v1", api_key="unused")
response = client.chat.completions.create(
    model="your-model",
    messages=[{"role": "user", "content": "Hello!"}]
)
```

**VSCode Copilot:**
```json
{ "github.copilot.advanced": { "serverUrl": "http://localhost:11435" } }
```

**Continue.dev:**
```json
{
  "models": [{
    "title": "Local Shimmy",
    "provider": "openai",
    "model": "your-model-name",
    "apiBase": "http://localhost:11435/v1"
  }]
}
```

**Cursor:** Set custom endpoint to `http://localhost:11435`

**LangChain (Python):**
```python
from langchain_openai import ChatOpenAI
llm = ChatOpenAI(base_url="http://localhost:11435/v1", api_key="unused", model="your-model")
```

---

## 5. Test It

```bash
# List loaded models
./shimmy list

# Quick curl test
curl -X POST http://localhost:11435/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "your-model",
    "messages": [{"role": "user", "content": "Hello!"}],
    "max_tokens": 50
  }'
```

---

## Troubleshooting

**No models found?**
```bash
./shimmy discover   # shows all discovery paths Shimmy checks
```

**Port already in use?**
```bash
./shimmy serve --bind 127.0.0.1:11436
```

**Need verbose output?**
```bash
RUST_BACKTRACE=1 SHIMMY_VERBOSE=1 SHIMMY_BASE_GGUF=/path/to/model.gguf ./shimmy serve
```

---

Next: [Configuration](Configuration) · [Supported Models](Supported-Models)
