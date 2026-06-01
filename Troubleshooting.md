**Languages:** [简体中文](Troubleshooting-zh-CN) · [繁體中文](Troubleshooting-zh-TW)

# Troubleshooting

Common failures, error messages, and platform-specific fixes for Shimmy v2.0.

---

## Enable Verbose Logging First

Before investigating any issue:

```bash
RUST_BACKTRACE=1 SHIMMY_VERBOSE=1 SHIMMY_BASE_GGUF=/path/to/model.gguf ./shimmy serve
```

`RUST_BACKTRACE=1` prints full stack traces on panic. `SHIMMY_VERBOSE=1` enables per-request timing and inference trace headers.

---

## Server Won't Start

### "Address already in use" — port conflict

Another process is already bound to the port (often a previous Shimmy instance or Ollama).

**Linux / macOS:**
```bash
lsof -i :11435
kill <PID>
```

**Windows (PowerShell):**
```powershell
netstat -ano | findstr :11435
Stop-Process -Id <PID>
```

**Or use a different port:**
```bash
SHIMMY_BIND_ADDRESS=127.0.0.1:11436 ./shimmy serve
```

---

### "Model not found" — no GGUF detected

```bash
# Set explicitly
SHIMMY_BASE_GGUF=/absolute/path/to/model.gguf ./shimmy serve

# See what Shimmy can find
./shimmy discover
```

Discovery order (checked top to bottom):
1. `SHIMMY_BASE_GGUF` env var
2. `SHIMMY_MODEL_PATHS` env var (colon-separated list)
3. `~/.cache/huggingface/hub/`
4. `~/.ollama/models/`
5. `~/.cache/lm-studio/models/`
6. `./models/` (relative to working directory)

---

### "failed to create adapter" — no GPU found

wgpu cannot find a usable GPU adapter.

**Linux — install Vulkan:**
```bash
# Ubuntu/Debian
sudo apt install vulkan-tools libvulkan1 mesa-vulkan-drivers
vulkaninfo   # verify

# NVIDIA
sudo apt install nvidia-driver-535  # or your current driver version
```

**Windows:** Update GPU drivers from NVIDIA/AMD/Intel website.

**Fallback to CPU:**
```bash
SHIMMY_ENGINE_BACKEND=llama ./shimmy serve   # llama.cpp CPU path
```

---

## Generation Issues

### Output is garbled / repetitive / stops immediately

1. Check the detected chat template in startup logs:
   ```
   [ARCH_REGISTRY] arch=llama ... template=chatml
   ```
2. Try overriding the template per-request:
   ```json
   { "model": "...", "template": "llama3", "messages": [...] }
   ```
3. Check `[PREFILL_SANITY]` log — `ppl_est` > 500 means something is fundamentally wrong with the prompt or model loading.

---

### Output cuts off too early

Increase `max_tokens` in your request. The default is 100 tokens.

```json
{ "max_tokens": 1000 }
```

---

### Context too short — messages being truncated

Set a larger context window:
```bash
SHIMMY_MAX_CTX=8192 ./shimmy serve
```

See [Extended Context](Extended-Context) for VRAM cost and quality tradeoffs.

---

## Performance Issues

### Slow first response

The first request includes model warm-up (shader compilation and KV cache allocation). Subsequent requests are significantly faster.

### Slow streaming

Streaming speed is limited by token generation rate. Large models on consumer GPUs typically generate 5–30 tokens/second. This is a hardware constraint, not a bug.

Check that the GPU is actually being used:
```bash
./shimmy gpu-info   # shows selected adapter
```

If you see a CPU adapter (e.g., `llvmpipe`), your GPU drivers are not exposing a WebGPU adapter. See "failed to create adapter" above.

---

## Platform-Specific

### Windows — DLL not found

Shimmy is a statically linked binary. If you see DLL errors, download the binary from the official GitHub releases page — don't build from source unless you have the full Rust toolchain installed.

### macOS — "cannot be opened because developer cannot be verified"

```bash
xattr -d com.apple.quarantine ./shimmy
```

### Linux — GLIBC version mismatch

Use the `musl` build if available, or build from source on your target machine.

---

## Getting Help

When opening an issue, include:

- OS and version
- GPU model and driver version
- `./shimmy --version` output
- Full log output with `RUST_BACKTRACE=1 SHIMMY_VERBOSE=1`
- The model file name (not the full path)
- The request you sent (curl command or code)

[Open an Issue](https://github.com/Michael-A-Kuykendall/shimmy-private/issues)

---

## TurboShimmy (INT4 KV) Issues

### Garbled output after enabling `--kv-quant int4`

Disable INT4 first to confirm the model works normally:

```bash
SHIMMY_KV_QUANT=f32 ./shimmy serve
```

If F32 works but INT4 doesn't, [open an issue](https://github.com/Michael-A-Kuykendall/shimmy/issues) with `RUST_BACKTRACE=1` log output.

### GPU resets / TDR crashes on Windows during long prompts

Use `--prefill-chunk 8` to reduce per-dispatch GPU work:

```bash
./shimmy serve --kv-quant int4 --prefill-chunk 8
```

This is more common on older GPUs (GTX 10xx/16xx series) with short GPU timeout windows.

### `[Airframe] GPU error:` appears during inference

This is the Airframe v0.2.1 error handler. It means a GPU validation error occurred during a shader dispatch. Include the full error text when [filing a bug report](https://github.com/Michael-A-Kuykendall/shimmy/issues).

### Prefill is slower with INT4

Each prefill step runs two extra WGSL passes per layer (pack K and V). On most GPUs overhead is <5%. If prefill is noticeably slow, try `--prefill-chunk 32` (fewer total dispatches).

See the [TurboShimmy](TurboShimmy) wiki page for full configuration reference.
