**Languages:** [English](Migration-v2) · [简体中文](Migration-v2-zh-CN)

# 遷移至 v2

本頁記錄了從 Shimmy v1 升級至 v2 所需的變更。大多數使用者只需更新一個環境變數並重新啟動。

---

## TL;DR 變更對比

| 方面 | v1 | v2 |
|------|----|----|
| 預設引擎 | llama.cpp | Airframe（WebGPU） |
| 模型路徑變數 | `SHIMMY_MODEL_PATH` | `SHIMMY_BASE_GGUF` |
| `--gpu-backend` 選項 | 有效 | 已忽略（Airframe 自動選擇） |
| MoE 模型 | 支援 | 需要 `--legacy` |
| API 端點 | `/v1/chat/completions` | 不變 |
| GGUF 檔案格式 | 相容 | 不變 |

---

## 重大變更

### 1. 預設引擎從 llama.cpp 改為 Airframe

v2 預設使用 Airframe GPU 引擎（基於 WebGPU）。對於大多數模型，推理結果等效，但啟動日誌不同。

如果需要回退到 llama.cpp：

```bash
shimmy serve --legacy
# 或
SHIMMY_ENGINE_BACKEND=legacy shimmy serve
```

### 2. `SHIMMY_BASE_GGUF` 現為必要

v1 允許透過多種變數名稱指定模型路徑。v2 統一使用 `SHIMMY_BASE_GGUF`：

```bash
# v1（已廢棄）
export SHIMMY_MODEL_PATH=/path/to/model.gguf

# v2（必要）
export SHIMMY_BASE_GGUF=/path/to/model.gguf
```

未設定此變數時，v2 會以錯誤退出而非靜默使用預設值。

### 3. `--gpu-backend` 選項已被忽略

v1 支援 `--gpu-backend cuda`、`--gpu-backend vulkan` 等選項。v2 中 Airframe 自動透過 WebGPU 選擇最佳 GPU 後端，該選項被忽略（不會報錯，但無效）。

如果之前的指令碼中有 `--gpu-backend` 參數，可以直接刪除。

### 4. MoE（混合專家）模型需要 `--legacy`

Airframe 尚不支援混合專家架構。如果使用的是 MoE 模型（如 Mixtral），需要新增 `--legacy`：

```bash
shimmy serve --legacy --model-path /path/to/mixtral.gguf
```

---

## 未變更的內容

以下內容在 v1 和 v2 之間保持完全相容：

- **API 端點**：`/v1/chat/completions`、`/v1/models`、`/api/health` 格式不變
- **GGUF 檔案**：v1 使用的所有 GGUF 檔案在 v2 中繼續有效
- **綁定位址**：`SHIMMY_BIND_ADDRESS` 和 `SHIMMY_PORT` 行為不變
- **串流格式**：SSE 回應格式（`data: {...}` / `data: [DONE]`）不變
- **`usage` 欄位**：`prompt_tokens`、`completion_tokens`、`total_tokens` 不變
- **客戶端程式碼**：所有 OpenAI SDK 相容程式碼無需更改

---

## 升級步驟

1. **更新環境變數**

   將所有 `SHIMMY_MODEL_PATH` 替換為 `SHIMMY_BASE_GGUF`：

   ```bash
   # 舊
   export SHIMMY_MODEL_PATH=/models/llama.gguf
   # 新
   export SHIMMY_BASE_GGUF=/models/llama.gguf
   ```

2. **移除 `--gpu-backend` 參數**（如果存在）

   從啟動指令碼中刪除 `--gpu-backend` 選項。

3. **檢查是否使用 MoE 模型**

   如果使用 Mixtral 或其他 MoE 模型，新增 `--legacy`。

4. **驗證 GPU 偵測**

   ```bash
   shimmy gpu-info
   ```

   確認顯示正確的 GPU 轉接器，而非 CPU 回退。

5. **執行健康檢查**

   ```bash
   shimmy serve &
   curl http://127.0.0.1:8080/api/health
   ```

---

## 回滾說明

如果 v2 出現問題，可以透過以下方式回退到 llama.cpp 行為：

```bash
SHIMMY_ENGINE_BACKEND=legacy shimmy serve
```

這會使 v2 二進位檔案使用 llama.cpp 後端，行為與 v1 基本一致，同時保留 v2 的 API 改進。

完全回退到 v1 二進位：下載對應平台的 v1 發行版並替換二進位檔案即可，API 端點完全相容。
