**Languages:** [简体中文](Performance-zh-CN) · [繁體中文](Performance-zh-TW)

# Performance

Shimmy with the Airframe engine delivers fast, memory-efficient local inference.

---

## Throughput (Tokens / Second)

Results on consumer hardware. Actual throughput depends on model size, quantization type, and GPU.

| Model | GPU | Quant | Context | Tokens/sec |
|---|---|---|---|---|
| TinyLlama 1.1B | NVIDIA RTX 3060 (12 GB) | Q4_0 | 2048 | ~80–120 |
| Llama-3.2-1B | NVIDIA RTX 3060 | Q4_K_M | 4096 | ~60–90 |
| Llama-3.2-3B | NVIDIA RTX 3060 | Q4_K_M | 4096 | ~25–40 |
| phi-2 (2.7B) | NVIDIA RTX 3060 | Q4_K_M | 2048 | ~20–35 |
| Gemma-2-2B | NVIDIA RTX 3060 | Q4_K_M | 4096 | ~25–40 |

> Note: First request includes GPU warm-up (shader compilation). Subsequent requests run at full speed.

---

## Memory Usage

Shimmy's memory footprint = model weights (VRAM) + KV cache (VRAM) + host process (~50–100 MB RAM).

### Default (F32 KV cache)

| Model | Quant | Weights VRAM | KV @ 2048 | KV @ 8192 |
|---|---|---|---|---|
| TinyLlama 1.1B | Q4_0 | ~638 MB | ~88 MB | ~352 MB |
| Llama-3.2-1B | Q4_K_M | ~770 MB | ~128 MB | ~512 MB |
| Llama-3.2-3B | Q4_K_M | ~1.9 GB | ~192 MB | ~768 MB |
| phi-2 (2.7B) | Q4_K_M | ~1.7 GB | ~176 MB | ~704 MB |
| Gemma-2-2B | Q4_K_M | ~1.6 GB | ~160 MB | ~640 MB |

### ⚡ With TurboShimmy INT4 (`--kv-quant int4`) — *New in v2.1.0*

~7× less KV cache VRAM across all models. Model weights are unchanged.

| Model | Weights VRAM | KV @ 2048 (INT4) | KV @ 8192 (INT4) | Total @ 2048 |
|---|---|---|---|---|
| TinyLlama 1.1B | ~638 MB | **~13 MB** | **~50 MB** | **~651 MB** |
| Llama-3.2-1B | ~770 MB | **~18 MB** | **~73 MB** | **~788 MB** |
| Llama-3.2-3B | ~1.9 GB | **~72 MB** | **~288 MB** | **~1.97 GB** |
| phi-2 (2.7B) | ~1.7 GB | **~25 MB** | **~100 MB** | **~1.73 GB** |
| Gemma-2-2B | ~1.6 GB | **~23 MB** | **~91 MB** | **~1.62 GB** |

Enable with `SHIMMY_KV_QUANT=int4` or `--kv-quant int4`. See [TurboShimmy](TurboShimmy) for full benchmark data and quality characteristics.

---

## Time to First Token (TTFT)

TTFT measures latency from request receipt to the first generated token. It includes:
- Prompt tokenization
- Full forward pass over the prompt (prefill)
- Sampling the first output token

For short prompts (< 100 tokens) on a modern GPU: typically 50–200 ms.
For long prompts (1000+ tokens): scales roughly linearly with prompt length.

---

## Startup Time

Shimmy loads from zero to ready in typically 1–5 seconds:
- GGUF file is memory-mapped (fast for large models on NVMe)
- GPU upload runs at PCIe bandwidth (~10–16 GB/s on PCIe 4.0)
- WGSL shader compilation runs once at first inference, then cached

---

## Running Benchmarks

```bash
# Built-in benchmark (runs a standard set of prompts and measures throughput)
./shimmy benchmark

# Check system status
./shimmy gpu-info
```

---

## Performance Tuning

**Maximize throughput:**
- Use Q4_K_M — best quality-per-VRAM tradeoff for K-quant models
- Set `SHIMMY_MAX_CTX` to the minimum you actually need — smaller KV cache = more VRAM headroom
- Keep the model in VRAM between requests (keep server running)

**Reduce VRAM usage:**
- Use Q4_0 for smallest VRAM footprint on supported models
- Reduce `SHIMMY_MAX_CTX` — each halving of context roughly halves KV cache
- Set `SHIMMY_VRAM_LIMIT_MB` to catch over-budget configurations at startup

**CPU fallback (no GPU):**
```bash
SHIMMY_ENGINE_BACKEND=llama ./shimmy serve
```
The llama.cpp legacy path supports CPU inference. Throughput will be significantly lower (typically 1–10 tokens/second on a modern CPU depending on model size).
