**Languages:** [?????????](Supported-Models-zh-CN) ?? [?????????](Supported-Models-zh-TW)

# Supported Models

Shimmy runs any GGUF model file. The following architectures and models are verified on Airframe 0.2.2.

---

## Validated Models

These models load and run correctly. All were tested with the Golden Reference Vault CPU oracle pipeline.

| Model | Architecture | Quant | Size | Min VRAM |
|---|---|---|---|---|
| TinyLlama-1.1B-Chat-v1.0 | Llama | Q4_0 | 638 MB | ~800 MB |
| Llama-3.2-1B-Instruct | Llama | Q4_K_M | 770 MB | ~1 GB |
| Llama-3.2-3B-Instruct | Llama | Q4_K_M | 1.9 GB | ~2.5 GB |
| DeepSeek-LLM-7B-Chat | Llama | Q4_K_M | 4.0 GB | ~5 GB |
| DeepSeek-Coder-6.7B-Instruct | Llama | Q4_K_M | 3.9 GB | ~5 GB |
| Qwen2-0.5B-Instruct | Qwen2 | Q4_K_M | 379 MB | ~600 MB |
| Qwen2-1.5B-Instruct | Qwen2 | Q4_K_M | 940 MB | ~1.2 GB |
| Qwen2-7B-Instruct | Qwen2 | Q4_K_M | 4.5 GB | ~6 GB |
| Qwen3-0.6B | Qwen3 | Q4_K_M | 378 MB | ~600 MB |
| Qwen3-1.7B | Qwen3 | Q4_K_M | 1.2 GB | ~1.5 GB |
| Qwen3-4B | Qwen3 | Q4_K_M | 2.4 GB | ~3 GB |
| Qwen3-8B | Qwen3 | Q4_K_M | 4.8 GB | ~6 GB |
| Gemma-2-2B-it | Gemma-2 | Q4_K_M | 1.6 GB | ~2 GB |
| Gemma-2-9B-it | Gemma-2 | Q4_K_M | 5.5 GB | ~7 GB |
| Phi-3.5-mini-instruct | Phi-3 | Q4_K_M | 2.3 GB | ~3 GB |
| Phi-2 | Phi-2 | Q4_K_M | 1.7 GB | ~2.2 GB |
| StarCoder2-3B | StarCoder2 | Q4_K_M | 1.8 GB | ~2.3 GB |
| GPT-2 | GPT-2 | Q4_K_M | 107 MB | ~200 MB |

> **Qwen3:** Requires Airframe >= 0.2.2 (tied embeddings fix). Set  on consumer hardware.
> **Qwen2/7B+:** Set  to avoid 28 GB KV cache on large-context models.

---

## Larger Models (high VRAM)

| Model | Architecture | Quant | Size | Notes |
|---|---|---|---|---|
| Mixtral-8x7B-Instruct | Mistral MoE | Q4_K_M | 26 GB | Dense layers only in current release |
| Qwen2.5-Coder-32B | Qwen2 | Q4_K_M | 19 GB | Requires >= 20 GB VRAM |

---

## Supported Quantization Types

| Type | GGML ID | Bits/weight | Notes |
|---|---|---|---|
|  | 0 | 32 | Raw floats |
|  | 1 | 16 | Half-precision |
|  | 2 | 4.5 | Block quantization, 32-element blocks |
|  | 7 | 8.5 | Block quantization, high quality |
|  | 12 | ~4.5 | K-quant superblocks (256 elements) |
|  | 13 | ~5.5 | K-quant, higher quality than Q4_K |
|  | 14 | ~6.5 | K-quant, near-F16 quality |

> **Q4_K_M** is a mixed-precision format: most layers use Q4_K, the most sensitive tensors use Q5_K or Q6_K. Shimmy handles the full mixed layout automatically.

---

## Supported Architectures

- **Llama** -- LLaMA 1/2/3, Mistral, DeepSeek, and all Llama-derived variants
- **Qwen2** -- Qwen2, Qwen2.5 series (fixed in v2.2 / Airframe 0.2.2)
- **Qwen3** -- Qwen3 series with tied embeddings (fixed in v2.2 / Airframe 0.2.2)
- **Gemma-2** -- Google Gemma-2 series (fixed in v2.2 / Airframe 0.2.2)
- **Phi-3 / Phi-2** -- Microsoft Phi series
- **StarCoder2** -- BigCode StarCoder2
- **GPT-2** -- Original OpenAI GPT-2 (completion, not chat)
