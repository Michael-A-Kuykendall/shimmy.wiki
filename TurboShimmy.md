**Languages:** [简体中文](TurboShimmy-zh-CN) · [繁體中文](TurboShimmy-zh-TW)

# ⚡ TurboShimmy — INT4 KV Cache Compression

TurboShimmy is Shimmy's on-GPU INT4 KV-cache compression system, shipping in **v2.1.0**. It squeezes the KV cache from 32-bit floats down to per-head-vector 4-bit integers — entirely in WGSL compute shaders with no CPU roundtrips — delivering ~7× less KV VRAM with no measurable quality loss at normal context lengths.

**One env var. ~7× less KV VRAM. Same output quality.**

---

## Quick Start

```bash
# Enable TurboShimmy
SHIMMY_KV_QUANT=int4 ./shimmy serve

# Or via CLI flag
./shimmy serve --kv-quant int4

# Windows / older GPUs: add --prefill-chunk to prevent TDR resets on long prompts
./shimmy serve --kv-quant int4 --prefill-chunk 8
```

---

## Why It Matters

TurboShimmy changes what fits on consumer GPUs:

| GPU VRAM | Without TurboShimmy | With TurboShimmy (`--kv-quant int4`) |
|---|---|---|
| 3 GB | Llama-3.2-1B only | **Llama-3.2-3B fits ✅** |
| 4 GB | Llama-3.2-3B, ctx=2048 (tight) | **Llama-3.2-3B at ctx=8192 ✅** |
| 6 GB | 3B models, short context | **7B models with reasonable context ✅** |
| 8 GB | 7B models at short context | **7B models at 8K+ context ✅** |

---

## VRAM Savings

### By Model (ctx = 2048)

KV cache savings are approximately constant (~7×) across architectures because the compression ratio depends on head dimension, which is fixed per architecture. The savings grow in absolute terms with larger models and longer contexts.

| Model | F32 KV | INT4 KV | Savings |
|---|---|---|---|
| TinyLlama 1.1B (Q4_0) | 88 MB | ~13 MB | **~7× less** |
| Llama-3.2-1B (Q4_K_M) | ~128 MB | ~18 MB | **~7× less** |
| Llama-3.2-3B (Q4_K_M) | ~512 MB | ~72 MB | **~7× less** |
| phi-2 (2.7B, Q4_K_M) | ~176 MB | ~25 MB | **~7× less** |
| Gemma-2-2B (Q4_K_M) | ~160 MB | ~23 MB | **~7× less** |

### Full VRAM Budget (Llama-3.2-3B, ctx=2048)

| Component | F32 mode | INT4 mode |
|---|---|---|
| Model weights | ~1.9 GB | ~1.9 GB *(unchanged)* |
| KV cache | ~512 MB | **~72 MB** |
| **Total** | **~2.4 GB** | **~2.0 GB** |
| Min GPU needed | 3 GB (tight) | **2.5 GB ✅** |

### Context Scaling

KV cache scales linearly with context. At ctx=8192, the savings are even more dramatic:

| Model | F32 KV @ 8192 | INT4 KV @ 8192 |
|---|---|---|
| Llama-3.2-3B | ~2.0 GB | **~288 MB** |
| Llama-3.2-1B | ~512 MB | **~73 MB** |

---

## Quality Characteristics

TurboShimmy uses **per-head-vector bias-8 nibble INT4 encoding**. Each head vector is independently quantized with its own scale (`max_abs / 7.0`), which means quantization errors are local to each head vector and do not accumulate across vectors.

### Needle-in-a-Haystack Results (Llama-3.2-3B, ctx=2048)

| Insertion depth | F32 retrieval | INT4 retrieval | Delta |
|---|---|---|---|
| 15% | 100% | 100% | **0%** |
| 50% | 100% | 100% | **0%** |
| 85% | 100% | 100% | **0%** |

**Zero measurable retrieval degradation at ctx≤2048.** For longer contexts (>4096), minor numeric rounding may accumulate — F32 remains the default. For quality-critical long-context workloads, leave `SHIMMY_KV_QUANT` unset.

Full benchmark data is in [`artifacts/`](https://github.com/Michael-A-Kuykendall/airframe/tree/master/artifacts) in the Airframe repository.

---

## When to Use

| Scenario | Recommendation |
|---|---|
| 3B model on a ≤4 GB GPU | `--kv-quant int4` — often the difference between fits / doesn't |
| 7B model at long context | `--kv-quant int4` — saves hundreds of MB |
| Short chat sessions (ctx ≤ 2048) | `--kv-quant int4` — safe, no quality tradeoff |
| Long-form generation (ctx > 8192) | F32 default — keep maximum quality |
| Benchmark / eval pipelines | F32 for reproducibility |
| Windows + TDR crashes on long prompts | `--kv-quant int4 --prefill-chunk 8` |

---

## How It Works

TurboShimmy runs entirely on the GPU — no CPU roundtrips during inference.

1. **Write path (attention):** After computing attention, each K or V head vector is quantized to INT4 nibbles by a WGSL compute shader. The max absolute value of the vector is stored as the F32 scale factor.

2. **Storage format:** Keys and values are stored as packed U32 arrays (8 nibbles per U32) plus F32 scale arrays (one scale per head vector). This is the ~7× compressed representation.

3. **Read path (attention scores):** Before computing attention scores, a dequantization shader reconstructs F32 values from `nibbles × scale`. Attention arithmetic proceeds in F32.

4. **Helical context-shift:** When the KV cache fills and context needs to slide, the helical shift operates directly on the packed INT4 representation — no decompression needed for the shift itself.

The WGSL kernels are `sh_kv_pack_int4.wgsl` and `sh_kv_unpack_int4.wgsl` in the Airframe engine's `assets/` directory.

---

## Configuration Reference

| Variable | CLI Flag | Default | Description |
|---|---|---|---|
| `SHIMMY_KV_QUANT` | `--kv-quant` | `f32` | KV cache quantization: `f32` (default) or `int4` (TurboShimmy) |
| `SHIMMY_PREFILL_CHUNK` | `--prefill-chunk` | `64` | Prompt tokens processed per GPU dispatch. Reduce to `8`–`16` on Windows if you see GPU TDR resets during long prompts. |

---

## Troubleshooting

**Garbled or low-quality output with INT4 enabled:**

Disable INT4 first (`SHIMMY_KV_QUANT=f32`) to confirm the model works in default mode. If F32 works but INT4 doesn't, [open an issue](https://github.com/Michael-A-Kuykendall/shimmy/issues) with `RUST_BACKTRACE=1` log output.

**"[Airframe] GPU error:" during inference:**

This is Airframe's error handler (added in v0.2.1). It means a GPU validation error occurred during a shader dispatch. Include the full error text when filing a bug report.

**GPU resets / TDR crashes on Windows:**

Add `--prefill-chunk 8` to reduce per-dispatch GPU work. This is more common on older GPUs (GTX 10xx/16xx series) that have a short GPU timeout window.

**Prefill is slower with INT4:**

Each prefill step runs two extra WGSL passes (pack K, pack V) per layer. On most GPUs this is <5% overhead. If prefill is noticeably slower, try `--prefill-chunk 32` (larger chunks = fewer total dispatches).

---

## See Also

- [Configuration](Configuration) — full env var and CLI reference
- [Airframe Engine](Airframe-Engine) — GPU inference pipeline architecture
- [Performance](Performance) — throughput and memory usage benchmarks
- [Troubleshooting](Troubleshooting) — GPU errors, OOM, Windows TDR fixes
