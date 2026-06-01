**Languages:** [English](Configuration) · [简体中文](Configuration-zh-CN)

# 設定

Shimmy 透過環境變數和命令列選項進行設定。無需設定檔。

---

## 必要環境變數

### `SHIMMY_BASE_GGUF`

指定要載入的 GGUF 模型檔案路徑。這是啟動服務所必須設定的變數。

```bash
export SHIMMY_BASE_GGUF=/path/to/model.gguf
shimmy serve
```

---

## 選用環境變數

### `SHIMMY_ENGINE_BACKEND`

選擇推理引擎後端。

| 值 | 說明 |
|----|------|
| `airframe`（預設） | Airframe GPU 引擎，使用 WebGPU |
| `legacy` | 回退至 llama.cpp 路徑 |

```bash
SHIMMY_ENGINE_BACKEND=legacy shimmy serve
```

### `SHIMMY_MAX_CTX`

覆寫模型的原生上下文長度。用於限制 KV 快取的 VRAM 佔用，或在支援的模型上啟用更長上下文。

```bash
SHIMMY_MAX_CTX=4096 shimmy serve
```

### `SHIMMY_PORT`

服務監聽埠。預設值：`8080`。

```bash
SHIMMY_PORT=9000 shimmy serve
```

### `SHIMMY_BIND_ADDRESS`

服務監聽位址。預設值：`127.0.0.1`（僅本機存取）。設定為 `0.0.0.0` 可允許網路存取。

```bash
SHIMMY_BIND_ADDRESS=0.0.0.0 shimmy serve
```

> **安全提示：** 將服務暴露在 `0.0.0.0` 時，請確保防火牆規則正確設定，避免未授權存取。

### `SHIMMY_VRAM_LIMIT_MB`

覆寫 VRAM 預算上限（單位：MB）。Shimmy 會在分配超出此限制時發出警告。預設值根據偵測到的 GPU 自動設定（RTX 3060 為 10500 MB）。

```bash
SHIMMY_VRAM_LIMIT_MB=8000 shimmy serve
```

### `SHIMMY_KV_QUANT`

啟用 KV 快取量化。設為 `int4` 可將 KV 快取顯示記憶體減少約 7 倍（TurboShimmy）。

| 値 | 說明 |
|----|------|
| 未設定（預設） | F32 KV 快取，最高精度 |
| `int4` | 逐頂向量 INT4 快取，約 7× 顯示記憶體節省 |

```bash
SHIMMY_KV_QUANT=int4 shimmy serve
```

詳見 [TurboShimmy](TurboShimmy-zh-TW)。

### `SHIMMY_PREFILL_CHUNK`

將預填充階段分塊以指定的 token 塊大小序列執行。Windows 上使用 INT4 KV 時，設為 `8` 可預防 GPU TDR 重置。

```bash
SHIMMY_PREFILL_CHUNK=8 shimmy serve --kv-quant int4
```

建議：Windows 上設為 `8`（穩定性最佳），生產 Linux 環境設為 `32`。

---

## 除錯環境變數

控制日誌詳細程度。可選值：`error`、`warn`、`info`（預設）、`debug`、`trace`。

```bash
SHIMMY_LOG_LEVEL=debug shimmy serve
```

### `SHIMMY_VERBOSE`

設定為 `1` 可啟用詳細的推理診斷輸出，包括 `[ARCH_REGISTRY]`、`[VRAM_BUDGET]` 和 `[PREFILL_SANITY]` 日誌。

```bash
SHIMMY_VERBOSE=1 shimmy serve
```

### `RUST_BACKTRACE`

設定為 `1` 可在崩潰時輸出完整的 Rust 堆疊追蹤。排查問題時強烈建議開啟。

```bash
RUST_BACKTRACE=1 shimmy serve
```

### `RUST_LOG`

精細控制 Rust 模組日誌等級。例如：

```bash
RUST_LOG=shimmy=debug,wgpu=warn shimmy serve
```

---

## CLI 選項：`shimmy serve`

```
shimmy serve [選項]
```

| 選項 | 說明 | 預設值 |
|------|------|--------|
| `--bind <位址>` | 監聽位址 | `127.0.0.1` |
| `--port <埠>` | 監聽埠 | `8080` |
| `--model-path <路徑>` | GGUF 檔案路徑（優先於 `SHIMMY_BASE_GGUF`） | — |
| `--workers <數量>` | 工作執行緒數 | CPU 核心數 |
| `--legacy` | 強制使用 llama.cpp 後端 | 關閉 || `--kv-quant <格式>` | KV 快取量化格式（`int4`） | — |
| `--prefill-chunk <n>` | 預填充分塊大小（Windows TDR 防護用 `8`） | — |
範例：

```bash
shimmy serve --port 9000 --model-path /models/llama.gguf --bind 0.0.0.0
```

---

## 其他命令

### `shimmy list`

列出在模型探索路徑中找到的所有 GGUF 檔案：

```bash
shimmy list
```

### `shimmy discover`

顯示 Shimmy 搜尋模型檔案的完整路徑清單：

```bash
shimmy discover
```

### `shimmy gpu-info`

顯示偵測到的 GPU 資訊、可用 VRAM 和 WebGPU 能力：

```bash
shimmy gpu-info
```

### `shimmy generate`

命令列快速文字生成（用於測試，不啟動 HTTP 服務）：

```bash
shimmy generate --prompt "Hello, world" --max-tokens 64
```

---

## 模型探索路徑

執行 `shimmy list` 或 `shimmy serve`（未指定 `--model-path`）時，Shimmy 按以下順序搜尋 GGUF 檔案：

1. `SHIMMY_BASE_GGUF` 環境變數指定的路徑
2. 目前工作目錄（`./`）
3. `~/.shimmy/models/`
4. `~/.local/share/shimmy/models/`（Linux）
5. `~/Library/Application Support/shimmy/models/`（macOS）
6. `%APPDATA%\shimmy\models\`（Windows）

---

## 完整正式環境啟動範例

```bash
export SHIMMY_BASE_GGUF=/srv/models/Llama-3.2-3B-Instruct-Q4_K_M.gguf
export SHIMMY_PORT=8080
export SHIMMY_BIND_ADDRESS=0.0.0.0
export SHIMMY_MAX_CTX=8192
export SHIMMY_VRAM_LIMIT_MB=10000
export RUST_BACKTRACE=1

shimmy serve
```

確認服務就緒：

```bash
curl http://127.0.0.1:8080/api/health
```
