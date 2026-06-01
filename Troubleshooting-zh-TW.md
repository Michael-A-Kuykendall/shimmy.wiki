**Languages:** [English](Troubleshooting) · [简体中文](Troubleshooting-zh-CN)

# 疑難排解

---

## 首先：啟用詳細日誌

在回報任何問題之前，請先啟用詳細日誌以獲取完整資訊：

```bash
RUST_BACKTRACE=1 SHIMMY_VERBOSE=1 shimmy serve
```

這會啟用：
- `[ARCH_REGISTRY]`：模型架構偵測結果
- `[VRAM_BUDGET]`：顯示記憶體分配情況
- `[PREFILL_SANITY]`：首次推理品質訊號
- Rust 崩潰時的完整堆疊追蹤

---

## 伺服器無法啟動

### 埠衝突（`Address already in use`）

**症狀：** 伺服器報錯 `Address already in use (os error 98)` 或類似錯誤。

**Linux / macOS 修復：**

```bash
# 查找佔用 8080 埠的程序
lsof -i :8080
# 終止該程序
kill -9 <PID>
```

**Windows 修復（PowerShell）：**

```powershell
netstat -ano | findstr :8080
# 找到 PID 後終止
taskkill /PID <PID> /F
```

或者改用其他埠：

```bash
SHIMMY_PORT=9000 shimmy serve
```

---

## 找不到模型

**症狀：** 啟動時報錯 `Model file not found` 或 `SHIMMY_BASE_GGUF is not set`。

**解決方法：**

1. 確保設定了 `SHIMMY_BASE_GGUF` 環境變數：
   ```bash
   export SHIMMY_BASE_GGUF=/path/to/your/model.gguf
   ```

2. 使用 `shimmy discover` 查看模型搜尋路徑：
   ```bash
   shimmy discover
   ```

3. 使用 `shimmy list` 確認 Shimmy 能找到你的 GGUF 檔案：
   ```bash
   shimmy list
   ```

模型搜尋路徑（按優先級排序）：
- `SHIMMY_BASE_GGUF` 環境變數
- 目前目錄 `./`
- `~/.shimmy/models/`
- `~/.local/share/shimmy/models/`（Linux）
- `~/Library/Application Support/shimmy/models/`（macOS）
- `%APPDATA%\shimmy\models\`（Windows）

---

## 找不到 GPU 轉接器

**症狀：** 啟動時報錯 `No suitable GPU adapter found` 或 `wgpu error`。

**Linux（安裝 Vulkan）：**

```bash
# Ubuntu / Debian
sudo apt install libvulkan1 vulkan-tools

# Fedora
sudo dnf install vulkan-loader vulkan-tools
```

**Windows：** 更新顯示卡驅動程式至最新版本。Airframe 使用 DirectX 12，通常隨驅動程式自動安裝。

**CPU 回退（無 GPU 時）：**

```bash
shimmy serve --legacy
```

llama.cpp 後端支援純 CPU 推理，但速度會慢很多。

---

## 生成問題

### 輸出亂碼或隨機語言切換

通常是對話模板偵測錯誤，或 VRAM 壓力導致數值損壞。

**排查步驟：**

1. 檢查 `[PREFILL_SANITY]` 日誌中的 `ppl_est`：
   - `ppl_est > 500`：VRAM 壓力。先降低 `SHIMMY_MAX_CTX`。
   - `ppl_est < 50` 但輸出仍異常：模板問題，檢查 `[ARCH_REGISTRY]` 中的 `chat_template`。

2. 降低上下文以排除 VRAM 問題：
   ```bash
   SHIMMY_MAX_CTX=2048 shimmy serve
   ```

### 輸出重複

模型進入重複迴圈通常是溫度設定問題或停止令牌處理異常。

```json
{
  "temperature": 0.7,
  "top_p": 0.95
}
```

避免 `temperature=0.0` 配合複雜問題（貪婪解碼可能在某些情況下產生重複）。

---

## 輸出過早截斷

**症狀：** 回應在完成前被截斷。

增大請求中的 `max_tokens`：

```json
{
  "max_tokens": 1024
}
```

預設值為 256。長文字生成任務需要更大的值。

---

## 上下文太短

**症狀：** 歷史訊息被忽略，或收到上下文溢位相關錯誤。

```bash
SHIMMY_MAX_CTX=8192 shimmy serve
```

注意增大上下文會消耗更多 VRAM。查看 `[VRAM_BUDGET]` 日誌確認是否在預算內。

---

## 效能問題

### 首次回應很慢

GPU 需要預熱（著色器編譯和 GPU 狀態初始化）。第一次請求通常比後續請求慢 2-5 秒。這是正常現象。

### 串流輸出速度慢

檢查 GPU 是否被正確使用：

```bash
shimmy gpu-info
```

如果顯示 `backend: cpu`，說明 GPU 未被識別，請檢查驅動程式和 Vulkan 安裝。

---

## 平台特定問題

### Windows：DLL 缺失

**症狀：** 啟動時報錯 `The code execution cannot proceed because xxx.dll was not found`。

安裝 [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)（x64 版本）。

### macOS：未驗證的開發者

**症狀：** macOS 阻止執行並提示「無法驗證開發者」。

```bash
xattr -cr ./shimmy
```

### Linux：GLIBC 版本過舊

**症狀：** 報錯 `GLIBC_2.xx not found`。

預編譯二進位檔案需要較新版本的 GLIBC。建議從原始碼編譯：

```bash
cargo build --release --bin shimmy
```

---

## 提 Issue 時需要包含的資訊

提交 GitHub Issue 時，請提供以下資訊：

1. **作業系統和版本**（如 Ubuntu 22.04、Windows 11）
2. **GPU 型號和驅動程式版本**（`shimmy gpu-info` 輸出）
3. **Shimmy 版本**（`shimmy --version` 輸出）
4. **完整錯誤日誌**（啟用 `RUST_BACKTRACE=1 SHIMMY_VERBOSE=1`）
5. **使用的 GGUF 檔案名稱**
6. **`SHIMMY_MAX_CTX` 設定**（如有）
7. **重現步驟**
---

## TurboShimmy（INT4 KV）問題

### 啟用 INT4 後輸出亂碼或重複

**症狀：** 生成內容亂碼、重複卡頓或明顯品質下降。

**診斷：** 關閉 INT4 對比：

```bash
# 不設定 SHIMMY_KV_QUANT，正常執行
shimmy serve
```

如果關閉 INT4 後正常，請[提交 Issue](https://github.com/Michael-A-Kuykendall/shimmy/issues)並附上 `shimmy gpu-info` 輸出。

### Windows GPU TDR 重置（黑屏 / 馨動程式崩潰）

**症狀：** Windows 在預填充期間重置 GPU 馨動程式。

**修復：** 啟用預填充分塊：

```bash
SHIMMY_KV_QUANT=int4 shimmy serve --prefill-chunk 8
```

將整個預填充過程分為小塊，避免執行過長。也可設定環境變數：`SHIMMY_PREFILL_CHUNK=8`。

### GPU 錯誤處理器輸出

**症狀：** 日誌顯示 GPU 錯誤但服務仍在執行。

**說明：** 這是預期行為。Airframe 配置了錯誤漸進處理器——GPU 錯誤會被記錄，服務會嘗試恢復而非直接崩潰。頻繁出現同一錯誤才需要處理。

### 預填充速度明顯變慢

**原因：** 設定 `--prefill-chunk 8` 开错了 GPU 流水線。在 Linux 上不需要此限制時，可使用 `--prefill-chunk 32` 平衡穩定性與速度。