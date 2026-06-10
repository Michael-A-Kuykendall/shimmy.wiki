**Languages:** [English](Airframe-Engine) · [简体中文](Airframe-Engine-zh-CN)

# Airframe 引擎

Airframe 是 Shimmy v2 的預設 GPU 推理後端，基於 WebGPU 構建，無需 CUDA 或 Vulkan SDK。

---

## 為什麼選擇 Airframe

| 特性 | Airframe | llama.cpp |
|------|----------|-----------|
| GPU 後端 | WebGPU（跨平台） | CUDA / Metal / Vulkan |
| 需要 SDK | 否（驅動程式即可） | 需要 CUDA Toolkit 或 Vulkan SDK |
| Windows 支援 | 開箱即用 | 需要 CUDA 或 Vulkan 安裝 |
| macOS 支援 | Metal via WebGPU | Metal |
| 量化支援 | Q4_0, Q8_0, Q4_K, Q5_K, F16, F32 | 同樣支援 |
| 首次令牌延遲 | 50–200 ms | 類似 |
| 吞吐量 | 與 llama.cpp 相當 | 基準 |
| 啟動日誌 | 詳細結構化（`[ARCH_REGISTRY]` 等） | 有限 |

---

## 工作原理

### 步驟 1：模型載入

Shimmy 透過記憶體映射（mmap）讀取 GGUF 檔案，解析中繼資料（架構、詞彙表、層數、注意力頭設定）。載入期間不進行 CPU 反量化。

### 步驟 2：GPU 上傳

張量透過 PCIe 匯流排上傳到 GPU 顯示記憶體。量化權重保持壓縮格式（Q4_0、Q4_K 等），在 GPU 上按需即時反量化。

### 步驟 3：推理迴圈

每個生成步驟在 GPU 上執行完整的前向傳播，包括：
- 令牌嵌入查詢
- 每層的注意力計算（Q/K/V 投影、RoPE、Softmax）
- 前饋網路（FFN）
- 殘差連接與層歸一化

### 步驟 4：KV 快取

KV（Key-Value）快取儲存每層已計算的注意力鍵值對，避免重複計算之前的令牌。快取大小由上下文長度、層數和注意力頭維度決定。

### 步驟 5：令牌採樣

將 logit 輸出轉換為機率分布，根據 `temperature` 和 `top_p` 參數採樣下一個令牌，重複直到達到停止條件。

---

## GPU 需求

Airframe 透過 WebGPU 抽象層支援主流 GPU：

| GPU 廠商 | 支援狀態 | 說明 |
|---------|---------|------|
| NVIDIA | ✅ 完整支援 | 透過 DirectX 12（Windows）/ Vulkan（Linux） |
| AMD | ✅ 完整支援 | 透過 DirectX 12（Windows）/ Vulkan（Linux） |
| Intel 整合顯示晶片 | ⚠️ 有限 | 顯示記憶體有限，僅適合小型模型 |
| Apple Silicon | ✅ 支援 | 透過 Metal via WebGPU |

**無需安裝 CUDA Toolkit 或 Vulkan SDK**——作業系統自帶的 GPU 驅動程式即可。

---

## 啟動診斷

每次啟動時 Airframe 會輸出三組結構化日誌，用於快速診斷問題。

### `[ARCH_REGISTRY]`

模型載入後立即輸出，顯示偵測到的架構參數：

```
[ARCH_REGISTRY] arch=llama  layers=22  vocab=32000  kv_heads=4  head_dim=64
```

如果出現 `[ARCH_TENSOR_MISSING] REQUIRED`，說明模型缺少必要張量，推理結果不可信。

### `[VRAM_BUDGET]`

KV 快取初始化後輸出，顯示顯示記憶體分配情況：

```
[VRAM_BUDGET] kv_cache=360 MB  output_head=120 MB  tracked_total=1089 MB  limit=10500 MB
```

如果出現 `WARN`，說明顯示記憶體分配超過上限，必須透過 `SHIMMY_MAX_CTX` 降低上下文長度。

---

## `[PREFILL_SANITY]` 品質訊號

首次推理（預填充階段）結束後輸出，提供模型健康度的快速量化指標：

```
[PREFILL_SANITY] arch=llama  ctx=2048  kv_cache=360MB  top1_prob=0.42  ppl_est=12.4  norm=24.3  OK
```

| `ppl_est`（困惑度估計） | 解讀 |
|----------------------|------|
| < 50 | 正常，模型運作正確 |
| 50–500 | 偏高，需關注但可能正常 |
| > 500 | 異常，幾乎總是 VRAM 壓力導致數值損壞 |

**診斷規則：** PPL > 500 時，先檢查 `[VRAM_BUDGET]` 警告，不要浪費時間調查模板或架構問題。

---

## 舊版 llama.cpp 路徑（歷史存檔）

llama.cpp 後端已於 v2.0 移除，Airframe 是唯一的推理路徑。

如需使用 llama.cpp，可切換至歷史存檔標籤：

```bash
git checkout archive/llama-cpp-era-v1.9.0
```

`--legacy` 旗標與 `SHIMMY_ENGINE_BACKEND=llama` 已不再有效。

---

## ⚡ TurboShimmy INT4 KV 快取

**Airframe v0.2.2 / Shimmy v2.1.0 新功能。** TurboShimmy 在 GPU 上將 KV 快取從 F32 壓縮為逐頂向量 INT4，在 ctx≤2048 時實現約 **7 倍** KV 顯示記憶體節省且無可測量品質損失。

```bash
# 啟用 TurboShimmy
SHIMMY_KV_QUANT=int4 ./shimmy serve
./shimmy serve --kv-quant int4
```

**顯示記憶體節省（ctx=2048）：**

| 模型 | F32 KV | INT4 KV | 節省 |
|---|---|---|---|
| TinyLlama 1.1B | 88 MB | ~13 MB | **約 7 倍** |
| Llama-3.2-3B | ~512 MB | ~72 MB | **約 7 倍** |

詳細基準資料、架構說明和故障排查，請參閱專題頁面 [TurboShimmy](TurboShimmy-zh-TW)。

> **注意：** `--legacy` 與 llama.cpp 後端已於 v2.0 移除。如需 llama.cpp，請切換至 `archive/llama-cpp-era-v1.9.0`。

---

## 目前限制

| 限制 | 說明 |
|------|------|
| 混合專家（MoE）模型 | 暫不支援，歷史 llama.cpp 路徑存檔於 `archive/llama-cpp-era-v1.9.0` |
| 融合 QKV 注意力投影 | Phi-3 / Phi-3.5 系列使用融合 QKV 張量，v0.2.2 起已完整支援 |
| 超大模型 | 權重超過約 2.1 GB 時，緩衝區綁定可能失敗（WebGPU 限制） |
| 並發請求 | 序列處理，不支援真正的並行推理 |
| 串流解碼速度 | 受 GPU 顯示記憶體頻寬限制，小型模型約 20–60 tokens/s |
