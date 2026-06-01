**Languages:** [English](Configuration) · [繁體中文](Configuration-zh-TW)

# 配置

Shimmy 通过环境变量和命令行选项进行配置。无需配置文件。

---

## 必需环境变量

### `SHIMMY_BASE_GGUF`

指定要加载的 GGUF 模型文件路径。这是启动服务所必须设置的变量。

```bash
export SHIMMY_BASE_GGUF=/path/to/model.gguf
shimmy serve
```

---

## 可选环境变量

### `SHIMMY_ENGINE_BACKEND`

选择推理引擎后端。

| 值 | 说明 |
|----|------|
| `airframe`（默认） | Airframe GPU 引擎，使用 WebGPU |
| `legacy` | 回退到 llama.cpp 路径 |

```bash
SHIMMY_ENGINE_BACKEND=legacy shimmy serve
```

### `SHIMMY_MAX_CTX`

覆盖模型的原生上下文长度。用于限制 KV 缓存的 VRAM 占用，或在支持的模型上启用更长上下文。

```bash
SHIMMY_MAX_CTX=4096 shimmy serve
```

### `SHIMMY_PORT`

服务监听端口。默认值：`8080`。

```bash
SHIMMY_PORT=9000 shimmy serve
```

### `SHIMMY_BIND_ADDRESS`

服务监听地址。默认值：`127.0.0.1`（仅本地访问）。设置为 `0.0.0.0` 可允许网络访问。

```bash
SHIMMY_BIND_ADDRESS=0.0.0.0 shimmy serve
```

> **安全提示：** 将服务暴露在 `0.0.0.0` 时，请确保防火墙规则正确配置，避免未授权访问。

### `SHIMMY_VRAM_LIMIT_MB`

覆盖 VRAM 预算上限（单位：MB）。Shimmy 会在分配超出此限制时发出警告。默认值根据检测到的 GPU 自动设定（RTX 3060 为 10500 MB）。

```bash
SHIMMY_VRAM_LIMIT_MB=8000 shimmy serve
```

### `SHIMMY_KV_QUANT`

启用 KV 缓存量化。设为 `int4` 可将 KV 缓存显存减少约 7 倍（TurboShimmy）。

| 值 | 说明 |
|----|------|
| 未设置（默认） | F32 KV 缓存，最高精度 |
| `int4` | 逐头向量 INT4 缓存，约 7× 显存节省 |

```bash
SHIMMY_KV_QUANT=int4 shimmy serve
```

详见 [TurboShimmy](TurboShimmy-zh-CN)。

### `SHIMMY_PREFILL_CHUNK`

将预填充阶段分块以指定的 token 块大小序列执行。Windows 上使用 INT4 KV 时，设为 `8` 可预防 GPU TDR 重置。

```bash
SHIMMY_PREFILL_CHUNK=8 shimmy serve --kv-quant int4
```

建议：Windows 上设为 `8`（稳定性最佳），生产 Linux 环境设为 `32`。

---

## 调试环境变量

控制日志详细程度。可选值：`error`、`warn`、`info`（默认）、`debug`、`trace`。

```bash
SHIMMY_LOG_LEVEL=debug shimmy serve
```

### `SHIMMY_VERBOSE`

设置为 `1` 可启用详细的推理诊断输出，包括 `[ARCH_REGISTRY]`、`[VRAM_BUDGET]` 和 `[PREFILL_SANITY]` 日志。

```bash
SHIMMY_VERBOSE=1 shimmy serve
```

### `RUST_BACKTRACE`

设置为 `1` 可在崩溃时输出完整的 Rust 堆栈跟踪。排查问题时强烈建议开启。

```bash
RUST_BACKTRACE=1 shimmy serve
```

### `RUST_LOG`

精细控制 Rust 模块日志级别。例如：

```bash
RUST_LOG=shimmy=debug,wgpu=warn shimmy serve
```

---

## CLI 选项：`shimmy serve`

```
shimmy serve [选项]
```

| 选项 | 说明 | 默认值 |
|------|------|--------|
| `--bind <地址>` | 监听地址 | `127.0.0.1` |
| `--port <端口>` | 监听端口 | `8080` |
| `--model-path <路径>` | GGUF 文件路径（优先于 `SHIMMY_BASE_GGUF`） | — |
| `--workers <数量>` | 工作线程数 | CPU 核心数 |
| `--legacy` | 强制使用 llama.cpp 后端 | 关闭 |
| `--kv-quant <格式>` | KV 缓存量化格式（`int4`） | — |
| `--prefill-chunk <n>` | 预填充分块大小（Windows TDR 防护用 `8`） | — |

示例：

```bash
shimmy serve --port 9000 --model-path /models/llama.gguf --bind 0.0.0.0
```

---

## 其他命令

### `shimmy list`

列出在模型发现路径中找到的所有 GGUF 文件：

```bash
shimmy list
```

### `shimmy discover`

显示 Shimmy 搜索模型文件的完整路径列表：

```bash
shimmy discover
```

### `shimmy gpu-info`

显示检测到的 GPU 信息、可用 VRAM 和 WebGPU 能力：

```bash
shimmy gpu-info
```

### `shimmy generate`

命令行快速文本生成（用于测试，不启动 HTTP 服务）：

```bash
shimmy generate --prompt "Hello, world" --max-tokens 64
```

---

## 模型发现路径

运行 `shimmy list` 或 `shimmy serve`（未指定 `--model-path`）时，Shimmy 按以下顺序搜索 GGUF 文件：

1. `SHIMMY_BASE_GGUF` 环境变量指定的路径
2. 当前工作目录（`./`）
3. `~/.shimmy/models/`
4. `~/.local/share/shimmy/models/`（Linux）
5. `~/Library/Application Support/shimmy/models/`（macOS）
6. `%APPDATA%\shimmy\models\`（Windows）

---

## 完整生产启动示例

```bash
export SHIMMY_BASE_GGUF=/srv/models/Llama-3.2-3B-Instruct-Q4_K_M.gguf
export SHIMMY_PORT=8080
export SHIMMY_BIND_ADDRESS=0.0.0.0
export SHIMMY_MAX_CTX=8192
export SHIMMY_VRAM_LIMIT_MB=10000
export RUST_BACKTRACE=1

shimmy serve
```

确认服务就绪：

```bash
curl http://127.0.0.1:8080/api/health
```
