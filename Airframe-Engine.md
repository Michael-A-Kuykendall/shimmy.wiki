**Languages:** [简体中文](Airframe-Engine-zh-CN) · [繁體中文](Airframe-Engine-zh-TW)

# Airframe Engine

Airframe is the GPU inference engine powering Shimmy. It is written entirely in Rust with WGSL compute shaders running via WebGPU (wgpu).

---

## Why Airframe?

Previous versions of Shimmy used llama.cpp as the inference backend. Airframe replaces it with a pure-Rust implementation that removes all C++ toolchain requirements and brings GPU acceleration to any machine with a WebGPU-capable adapter.

| | llama.cpp (v1.x) | Airframe (v2.2) |
|---|---|---|
| Language | C++ + Rust FFI | Pure Rust |
| GPU API | CUDA / Vulkan / OpenCL / MLX | WebGPU (wgpu) |
| Build requirement | C++ toolchain, GPU SDKs | `cargo build` only |
| GPU selection | Manual flag (`--gpu-backend cuda`) | Automatic via wgpu adapter enumeration |
| Precision | Mixed (quantized weights on GPU, F32 compute) | F32 compute throughout |
| MoE model support | Partial (dense layers) | Partial (dense layers) |

---

## How It Works

1. **Model load:** GGUF file is parsed and all weight tensors are read into host memory. The model architecture, layer count, vocabulary size, and context window are derived directly from the GGUF metadata — no hardcoded per-model constants.

2. **GPU upload:** Quantized weight tensors are uploaded to GPU storage buffers. Airframe uses a bindless layout — all tensors for each transformer layer are packed into a single buffer, reducing GPU bind overhead.

3. **Inference loop:** For each token position, Airframe dispatches WGSL compute shaders for dequantization, matrix multiplication, attention, and feed-forward computation. All arithmetic is performed in F32 on the GPU.

4. **KV cache:** Keys and values for each layer are stored in a pre-allocated GPU buffer sized to `SHIMMY_MAX_CTX`. Context is managed statefully — past key/value pairs are reused across turns without re-computing.

5. **Token sampling:** After the final layer, logits are transferred back to CPU and sampled using temperature + top-p.

---

## GPU Requirements

Airframe runs on any GPU with a working WebGPU adapter:

- **NVIDIA:** CUDA drivers expose a WebGPU adapter via wgpu's Vulkan backend (Linux/Windows) or dx12 (Windows)
- **AMD:** RDNA 2+ with Vulkan drivers (Linux/Windows)
- **Intel:** Integrated and Arc GPUs via Vulkan or DX12
- **Apple Silicon:** Metal backend via wgpu (macOS)

No CUDA toolkit, no Vulkan SDK, no Metal SDK installation required. The drivers themselves are sufficient.

To see which adapter was selected:
```bash
./shimmy gpu-info
```

---

## Startup Diagnostics

At startup Shimmy logs a `[ARCH_REGISTRY]` block with the detected model spec:

```
[ARCH_REGISTRY] arch=llama layers=22 vocab=32000 kv_heads=4 head_dim=64
[ARCH_REGISTRY] quantization=Q4_0 model_name=tinyllama
[VRAM_BUDGET] kv_cache=88 MB output_head=128 MB total=216 MB limit=10500 MB — OK
```

After the first generation request, `[PREFILL_SANITY]` logs a quality signal:

```
[PREFILL_SANITY] ppl_est=12.4 entropy=3.21 norm=1.05 top1_prob=0.18
```

- `ppl_est` > 500 indicates a serious problem — likely a template mismatch, wrong quantization type, or GPU compute error
- Normal range: ppl_est 5–50 for chat models

---

## Legacy llama.cpp Path (Historical)

The llama.cpp backend was removed in v2.0. Airframe is the only inference path.

Users who need llama.cpp can check out the historical archive tag:

```bash
git checkout archive/llama-cpp-era-v1.9.0
```

The `--legacy` flag and `SHIMMY_ENGINE_BACKEND=llama` are no longer active.

---

## ⚡ TurboShimmy INT4 KV Cache

New in **Airframe v0.2.2 / Shimmy v2.1.0**. TurboShimmy compresses the KV cache from F32 to per-head-vector INT4 entirely on the GPU, delivering ~7× less KV VRAM with no measurable quality loss at ctx≤2048.

```bash
# Enable TurboShimmy
SHIMMY_KV_QUANT=int4 ./shimmy serve
./shimmy serve --kv-quant int4
```

**VRAM savings (ctx=2048):**

| Model | F32 KV | INT4 KV | Savings |
|---|---|---|---|
| TinyLlama 1.1B | 88 MB | ~13 MB | **~7×** |
| Llama-3.2-3B | ~512 MB | ~72 MB | **~7×** |

See the dedicated [TurboShimmy](TurboShimmy) page for full benchmark data, architecture details, and troubleshooting.

---

## Limitations

- **MoE models:** Not yet supported by Airframe. Historical llama.cpp path is archived at `archive/llama-cpp-era-v1.9.0`.
- **Fused QKV tensors:** Phi-3 and Phi-3.5 use a fused QKV layout. Supported in Airframe v0.2.2. Planned for a future release.
- **Streaming decode speed:** Currently limited by per-token CPU/GPU round-trip for sampling. Batched generation is on the roadmap.
- **Models requiring > 16 GB VRAM:** Untested — pending remote GPU validation.
