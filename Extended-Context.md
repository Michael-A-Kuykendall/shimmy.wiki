**Languages:** [简体中文](Extended-Context-zh-CN) · [繁體中文](Extended-Context-zh-TW)

# Extended Context

How to run Shimmy beyond a model's native context window using YaRN RoPE scaling.

---

## What Is a Context Window?

A model's **context window** is the maximum number of tokens it can process at once — system prompt, conversation history, and the current message all count toward this limit.

Exceeding the limit causes silent truncation or degraded output. No error is raised.

**Token reference:**
- ~0.75 words per token in English
- A typical system prompt: 50–200 tokens
- A page of text: ~500–700 tokens
- 2048-token window: roughly 1.5 pages total

---

## Setting Context Size

```bash
# Use model's native context (default, best quality)
SHIMMY_BASE_GGUF=/path/to/model.gguf ./shimmy serve

# 4K context
SHIMMY_BASE_GGUF=/path/to/model.gguf SHIMMY_MAX_CTX=4096 ./shimmy serve

# 8K context
SHIMMY_BASE_GGUF=/path/to/model.gguf SHIMMY_MAX_CTX=8192 ./shimmy serve

# 16K context
SHIMMY_BASE_GGUF=/path/to/model.gguf SHIMMY_MAX_CTX=16384 ./shimmy serve
```

When `SHIMMY_MAX_CTX` exceeds the model's native context, Airframe automatically activates YaRN RoPE scaling to keep attention quality in range.

---

## When YaRN Activates

| Scenario | Result |
|---|---|
| `SHIMMY_MAX_CTX` not set | Native context used, no scaling, maximum quality |
| `SHIMMY_MAX_CTX` ≤ native context | Context clamped, no scaling |
| `SHIMMY_MAX_CTX` > native context | YaRN scale applied, KV cache resized |

> **Llama-3.2 note:** These models have a native context of 131072 tokens. Setting `SHIMMY_MAX_CTX=8192` on a Llama-3.2 model *reduces* context and does **not** activate YaRN — you're staying well within the trained range. YaRN only activates for models like TinyLlama (native: 2048) or Phi-2 (native: 2048).

---

## VRAM Cost

The KV cache grows linearly with context length:

```
KV_bytes = layers × kv_heads × head_dim × max_ctx × 2 × 4 bytes
```

**TinyLlama 1.1B** (22 layers, 4 KV heads, head_dim=64):

| Context | KV Cache |
|---|---|
| 2048 (native) | ~88 MB |
| 4096 | ~176 MB |
| 8192 | ~352 MB |
| 16384 | ~704 MB |

**Llama-3.2-1B** (16 layers, 8 KV heads, head_dim=64):

| Context | KV Cache |
|---|---|
| 2048 | ~128 MB |
| 4096 | ~256 MB |
| 8192 | ~512 MB |

---

## VRAM Budget Warning

Set `SHIMMY_VRAM_LIMIT_MB` to get a warning at startup if the projected allocation exceeds your GPU budget:

```bash
SHIMMY_VRAM_LIMIT_MB=6144 SHIMMY_MAX_CTX=16384 ./shimmy serve
```

Shimmy will log:
```
[VRAM_BUDGET] WARN: projected 7.2 GB exceeds limit 6.1 GB — suggest SHIMMY_MAX_CTX=12288
```

---

## Quality Expectations

YaRN scaling compresses position indices so the model stays within its trained positional range. In practice:

- **2× native (e.g., 4K on a 2K model):** Minimal quality loss. Works well for most tasks.
- **4× native (e.g., 8K on a 2K model):** Noticeable quality drop on long-range reasoning. Retrieval tasks still perform well.
- **8×+ native:** Significant degradation. Use only if you need the tokens and accept reduced coherence.

For models with large native contexts (Llama-3.2: 131K, StarCoder2: 16K, Gemma-2: 8K), you can set `SHIMMY_MAX_CTX` up to those limits without any scaling penalty.

---

## Recommended Settings by Use Case

| Use Case | Recommended `SHIMMY_MAX_CTX` |
|---|---|
| Chat / Q&A | Native (unset) |
| Code completion | 4096–8192 |
| Document summarization | 8192–16384 |
| Long document RAG retrieval | 8192 |
| Full-book analysis | Use a model with large native context (Llama-3.2) |
