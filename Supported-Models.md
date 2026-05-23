**Languages:** [简体中文](Supported-Models-zh-CN) · [繁體中文](Supported-Models-zh-TW)

# Supported Models

Shimmy v2.0 ships with GPU-verified support for 7 model architectures and 5 quantization types.

---

## Locally Validated (GPU Math Verified)

| Model | Architecture | Quant | Size | Native Context | Min VRAM |
|---|---|---|---|---|---|
| [TinyLlama-1.1B-Chat-v1.0](https://huggingface.co/TheBloke/TinyLlama-1.1B-Chat-v1.0-GGUF) | Llama | Q4_0 | 638 MB | 2048 | ~800 MB |
| [Llama-3.2-1B-Instruct](https://huggingface.co/bartowski/Llama-3.2-1B-Instruct-GGUF) | Llama | Q4_K_M | 770 MB | 131072 | ~1 GB |
| [Llama-3.2-3B-Instruct](https://huggingface.co/bartowski/Llama-3.2-3B-Instruct-GGUF) | Llama | Q4_K_M | 1.9 GB | 131072 | ~2.5 GB |
| [phi-2](https://huggingface.co/TheBloke/phi-2-GGUF) | Phi-2 | Q4_K_M | 1.7 GB | 2048 | ~2.2 GB |
| [gemma-2-2b-it](https://huggingface.co/bartowski/gemma-2-2b-it-GGUF) | Gemma-2 | Q4_K_M | 1.6 GB | 8192 | ~2 GB |
| [starcoder2-3b](https://huggingface.co/second-state/StarCoder2-3B-GGUF) | StarCoder2 | Q4_K_M | 1.8 GB | 16384 | ~2.3 GB |
| [gpt2](https://huggingface.co/ggerganov/ggml/blob/main/gpt-2-117M-q4_0.bin) | GPT-2 | Q4_K_M | 107 MB | 1024 | ~200 MB |

**GPU Math Verified** means the Airframe dequantization GPU kernel produces results that match the CPU reference implementation. This is confirmed independently for every tensor type in each model.

> **Note on Llama-3.2 context:** The native context is 131072 tokens. On consumer hardware, use `SHIMMY_MAX_CTX=8192` for a practical 8K window (~256 MB KV cache for the 1B model). See [Extended Context](Extended-Context).

---

## Roadmap — Larger Models

These require ≥ 16 GB VRAM and are pending remote GPU validation:

| Model | Architecture | Quant | Size |
|---|---|---|---|
| deepseek-coder-6.7b-instruct | Llama | Q4_K_M | 3.9 GB |
| deepseek-llm-7b-chat | Llama | Q4_K_M | 4.0 GB |
| qwen2-7b-instruct | Qwen2 | Q4_K_M | 4.5 GB |
| Phi-3.5-mini-instruct | Phi-3 | Q4_K_M | 2.3 GB |

---

## Supported Quantization Types

| Type | GGML ID | Bits/weight | Notes |
|---|---|---|---|
| `F32` | 0 | 32 | Raw floats — maximum precision |
| `F16` | 1 | 16 | Half-precision floats |
| `Q4_0` | 2 | 4.5 | 4-bit block quantization, 32-element blocks |
| `Q8_0` | 8 | 8.5 | 8-bit block quantization, 32-element blocks |
| `Q4_K` | 12 | ~4.5 | 4-bit K-quant superblocks (256 elements) — used in Q4_K_M GGUFs |
| `Q5_K` | 13 | ~5.5 | 5-bit K-quant superblocks — used alongside Q4_K in mixed-precision models |

> **What is Q4_K_M?** It's a mixed-precision format: most layers use `Q4_K`, a few use `Q5_K` or `Q6_K` for the most sensitive tensors. Shimmy handles the entire mixed layout automatically — no configuration needed.

---

## Supported Architectures

- **Llama** — LLaMA 1/2/3, Mistral, Qwen2, DeepSeek, and all Llama-derived variants
- **Phi-2** — Microsoft Phi-2
- **Gemma-2** — Google Gemma-2 series
- **StarCoder2** — BigCode StarCoder2
- **GPT-2** — Original OpenAI GPT-2
- **Qwen2** — Alibaba Qwen2 (pending validation)
- **Phi-3** — Microsoft Phi-3 (fused QKV planned)

Context window is read directly from each model's GGUF metadata — no hardcoded limits per model.

---

## VRAM Requirements

Minimum VRAM = model weights + KV cache.

KV cache grows linearly with context length:
```
KV_bytes = layers × kv_heads × head_dim × max_ctx × 2 × 4
```

For TinyLlama 1.1B at 2048 context: ~88 MB KV cache + ~638 MB weights ≈ ~800 MB total.

Use `SHIMMY_VRAM_LIMIT_MB` to set a budget and get a warning with a suggested `SHIMMY_MAX_CTX` value if you're over it.

---

## How to Add an Unsupported Model

1. Download the model's GGUF file
2. Set `SHIMMY_BASE_GGUF=/path/to/model.gguf` and start Shimmy
3. Check the startup logs for `[ARCH_REGISTRY]` — this shows what Shimmy detected
4. If output is garbled, check `[PREFILL_SANITY]` in logs (high perplexity indicates a template or architecture mismatch)
5. [Open an issue](https://github.com/Michael-A-Kuykendall/shimmy-private/issues) with the model name, GGUF metadata, and log output
