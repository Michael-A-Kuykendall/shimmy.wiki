**Languages:** [简体中文](Migration-v2-zh-CN) · [繁體中文](Migration-v2-zh-TW)

# Migrating from v1.x to v2.0

Shimmy v2.0 replaces llama.cpp with the Airframe WebGPU engine as the default inference backend. Most users can upgrade by just re-downloading the binary.

---

## TL;DR

| What changed | v1.x | v2.0 |
|---|---|---|
| Default engine | llama.cpp | Airframe (WGSL/WebGPU) |
| GPU acceleration | CUDA / Vulkan / OpenCL / MLX | WebGPU via wgpu (auto-selected) |
| Model path setting | `--model-path` or hardcoded | `SHIMMY_BASE_GGUF` env var (preferred) |
| `--gpu-backend cuda/vulkan` | Worked | **Ignored** — wgpu auto-selects |
| MoE models | Supported | Requires `--legacy` flag |
| Build from source | Required C++ toolchain | Rust only — `cargo build` |

---

## Breaking Changes

### 1. Default engine is now Airframe

No flag needed. The same `shimmy serve` command now uses Airframe:

```bash
# v1.x — implicit llama.cpp
shimmy serve --model-path /path/to/model.gguf

# v2.0 — same command, now Airframe
shimmy serve --model-path /path/to/model.gguf

# v2.0 preferred — use env var
SHIMMY_BASE_GGUF=/path/to/model.gguf shimmy serve
```

---

### 2. `SHIMMY_BASE_GGUF` is required

v1.x allowed hardcoded default model paths in some builds. v2.0 requires an explicit path via environment variable or `--model-path`. The server exits immediately with a clear error if neither is set.

---

### 3. `--gpu-backend` flags are silently ignored

In v1.x these flags forced a specific llama.cpp GPU backend. In v2.0, Airframe uses wgpu's adapter enumeration — the GPU is always auto-selected. Passing `--gpu-backend cuda` or `--gpu-backend vulkan` does nothing.

To see which adapter was selected:
```bash
./shimmy gpu-info
```

---

### 4. MoE models require `--legacy`

Mixture-of-Experts models (Mixtral, DeepSeek-MoE) are not supported by Airframe. Use the llama.cpp legacy path:

```bash
# v2.0 with MoE model
SHIMMY_ENGINE_BACKEND=llama shimmy serve --cpu-moe --n-cpu-moe 8
# or
shimmy serve --legacy --cpu-moe --n-cpu-moe 8
```

---

## What Stayed the Same

- All `/v1/` API endpoints — same request/response format
- GGUF model files — same files work unchanged
- `--bind` / `SHIMMY_BIND_ADDRESS` — same
- Streaming SSE format — same
- OpenAI SDK compatibility — unchanged
- `shimmy list`, `shimmy discover`, `shimmy generate` CLI commands — same

---

## Upgrade Steps

1. **Download** the v2.0 binary for your platform from [Releases](https://github.com/Michael-A-Kuykendall/shimmy-private/releases)
2. **Set** `SHIMMY_BASE_GGUF=/absolute/path/to/your-model.gguf`
3. **Remove** any `--gpu-backend` flags from your startup scripts
4. **Run** `./shimmy serve` — check startup logs for `[ARCH_REGISTRY]` to confirm the model loaded correctly
5. **MoE users:** Add `--legacy` or `SHIMMY_ENGINE_BACKEND=llama` to your startup command

---

## Rollback

If you need to stay on v1.x, download the last v1.x release from the releases page and use `SHIMMY_ENGINE_BACKEND=llama` to force the legacy path. The llama.cpp backend still works in v2.0 — it just isn't the default.
