**Languages:** [简体中文](Configuration-zh-CN) · [繁體中文](Configuration-zh-TW)

# Configuration

All configuration is via environment variables or command-line flags. No config file is required.

---

## Environment Variables

### Required

| Variable | Description |
|---|---|
| `SHIMMY_BASE_GGUF` | Absolute path to your GGUF model file |

```bash
export SHIMMY_BASE_GGUF=/path/to/Llama-3.2-1B-Instruct-Q4_K_M.gguf
```

### Inference Engine

| Variable | Default | Description |
|---|---|---|
| `SHIMMY_ENGINE_BACKEND` | `airframe` | `airframe` (GPU, default in v2.0) or `llama` (legacy llama.cpp path) |

### Context Window

| Variable | Default | Description |
|---|---|---|
| `SHIMMY_MAX_CTX` | model native | Max context in tokens. Set above the model's native context to enable YaRN RoPE scaling. |

```bash
export SHIMMY_MAX_CTX=4096   # 4K context
export SHIMMY_MAX_CTX=8192   # 8K context — YaRN activates automatically for models with smaller native context
```

### Server

| Variable | Default | Description |
|---|---|---|
| `SHIMMY_BIND_ADDRESS` | `127.0.0.1:11435` | Bind address and port |
| `SHIMMY_PORT` | `11435` | Port only (overrides port in bind address) |

### VRAM Budget

| Variable | Default | Description |
|---|---|---|
| `SHIMMY_VRAM_LIMIT_MB` | `10500` | Soft VRAM cap in MB. Shimmy logs a warning and suggests a lower `SHIMMY_MAX_CTX` if the computed allocation exceeds this. |

### KV Cache Compression (TurboShimmy)

| Variable | Default | Description |
|---|---|---|
| `SHIMMY_KV_QUANT` | `f32` | KV cache quantization: `f32` (default) or `int4` ([TurboShimmy](TurboShimmy) — ~7× less KV VRAM) |
| `SHIMMY_PREFILL_CHUNK` | `64` | Tokens processed per GPU dispatch during prefill. Reduce to `8` on Windows if you see GPU TDR resets on long prompts. |

### Debug / Logging

| Variable | Default | Description |
|---|---|---|
| `SHIMMY_LOG_LEVEL` | `warn` | Log level: `error`, `warn`, `info`, `debug`, `trace` |
| `SHIMMY_VERBOSE` | unset | Set to `1` for per-request timing and inference trace headers |
| `RUST_BACKTRACE` | unset | Set to `1` to print full stack traces on panic |
| `RUST_LOG` | unset | Fine-grained module-level log filter (overrides `SHIMMY_LOG_LEVEL`) |

### LoRA (legacy path only)

| Variable | Description |
|---|---|
| `SHIMMY_LORA_GGUF` | Path to LoRA adapter GGUF (llama.cpp engine only) |

---

## Command-Line Options

### `shimmy serve`

```bash
shimmy serve [OPTIONS]
```

| Option | Description |
|---|---|
| `--bind <ADDRESS>` | Bind address (default: `127.0.0.1:11435`) |
| `--port <PORT>` | Port only |
| `--model-path <PATH>` | GGUF model path (alternative to `SHIMMY_BASE_GGUF`) |
| `--workers <N>` | Worker threads (default: auto) |
| `--max-connections <N>` | Max concurrent connections (default: 100) |
| `--kv-quant <MODE>` | KV cache mode: `f32` (default) or `int4` ([TurboShimmy](TurboShimmy)) |
| `--prefill-chunk <N>` | Tokens per prefill dispatch. Set to `8` on Windows to prevent TDR resets. |
| `--legacy` | Force llama.cpp engine (required for MoE models) |

### Other Commands

```bash
shimmy list           # List all detected/loaded models
shimmy discover       # Show model discovery paths and what was found
shimmy gpu-info       # Show GPU adapter selected by wgpu
shimmy generate \     # One-shot generation (CLI, no server needed)
  --name model \
  --prompt "Hello" \
  --max-tokens 50
```

---

## Example: Full Production Start

```bash
export SHIMMY_BASE_GGUF=/models/Llama-3.2-3B-Instruct-Q4_K_M.gguf
export SHIMMY_MAX_CTX=8192
export SHIMMY_VRAM_LIMIT_MB=8192
export SHIMMY_LOG_LEVEL=info
./shimmy serve --bind 0.0.0.0:11435
```

---

## Model Discovery Paths

When `SHIMMY_BASE_GGUF` is not set, Shimmy searches these paths in order:

1. `SHIMMY_BASE_GGUF` env var
2. `SHIMMY_MODEL_PATHS` env var (colon-separated directory list)
3. `~/.cache/huggingface/hub/`
4. `~/.ollama/models/`
5. `~/.cache/lm-studio/models/`
6. `./models/` (relative to working directory)

Run `shimmy discover` to see what is found on each path.
