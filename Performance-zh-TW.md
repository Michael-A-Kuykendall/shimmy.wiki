**Languages:** [English](Performance) · [简体中文](Performance-zh-CN)

# 效能

本頁提供在參考硬體（RTX 3060 12 GB）上測得的 Shimmy 效能數據。實際效能因 GPU、驅動程式版本和系統負載而異。

---

## 吞吐量

以下數據在 RTX 3060 12 GB、Windows 11、Airframe 後端條件下測得：

| 模型 | 量化 | 參數量 | 吞吐量（tokens/s） |
|------|------|--------|------------------|
| TinyLlama-1.1B-Chat | Q4_0 | 1.1B | 45–60 |
| Llama-3.2-1B-Instruct | Q4_K_M | 1B | 40–55 |
| Llama-3.2-3B-Instruct | Q4_K_M | 3B | 18–28 |
| Phi-2 | Q4_K_M | 2.7B | 20–30 |
| Gemma-2-2B-IT | Q4_K_M | 2B | 22–32 |

> 吞吐量範圍反映不同提示長度和採樣溫度下的差異。

---

## 記憶體使用

### 預設（F32 KV 快取）

**VRAM = 模型権重 + KV 快取**

| 模型 | 権重大小 | KV cache @ 2048 | KV cache @ 8192 | 總計 @ 2048 | 總計 @ 8192 |
|------|---------|----------------|----------------|-----------|-----------|
| TinyLlama-1.1B | 609 MB | ~90 MB | ~360 MB | ~700 MB | ~970 MB |
| Llama-3.2-1B | 771 MB | ~100 MB | ~400 MB | ~871 MB | ~1.2 GB |
| Llama-3.2-3B | 1.9 GB | ~200 MB | ~800 MB | ~2.1 GB | ~2.7 GB |
| Phi-2 | 1.7 GB | ~180 MB | ~720 MB | ~1.9 GB | ~2.4 GB |
| Gemma-2-2B | 1.6 GB | ~160 MB | ~640 MB | ~1.8 GB | ~2.2 GB |

### ⚡ 使用 TurboShimmy INT4（`--kv-quant int4`）—— v2.1.0 新功能

**KV 快取壓縮約 7 倍，輸出品質不變。**

| 模型 | 権重大小 | INT4 KV @ 2048 | INT4 KV @ 8192 | 總計 @ 2048 | 總計 @ 8192 |
|------|---------|----------------|----------------|-----------|-----------|
| TinyLlama-1.1B | 609 MB | **~13 MB** | **~52 MB** | **~622 MB** | **~661 MB** |
| Llama-3.2-1B | 771 MB | **~14 MB** | **~57 MB** | **~785 MB** | **~828 MB** |
| Llama-3.2-3B | 1.9 GB | **~29 MB** | **~115 MB** | **~1.93 GB** | **~2.02 GB** |
| Phi-2 | 1.7 GB | **~26 MB** | **~103 MB** | **~1.73 GB** | **~1.80 GB** |
| Gemma-2-2B | 1.6 GB | **~23 MB** | **~91 MB** | **~1.62 GB** | **~1.69 GB** |

> 單行指令啟用：`SHIMMY_KV_QUANT=int4 shimmy serve`。小顯示記憶體 GPU（如 4 GB）尤其實用。詳見 [TurboShimmy](TurboShimmy-zh-TW)。

---

## 首次令牌時間（TTFT）

首次令牌時間是從發送請求到收到第一個生成令牌的時間。

| 提示長度 | 典型 TTFT |
|---------|----------|
| 短提示（< 100 tokens） | 50–200 ms |
| 中等提示（100–1000 tokens） | 200–1000 ms |
| 長提示（1000–4000 tokens） | 隨令牌數線性增長 |

TTFT 隨提示長度線性增長（預填充階段）。串流回應中，使用者看到第一個字元後，後續令牌以大致恆定速率到達。

---

## 啟動時間

從執行 `shimmy serve` 到服務就緒，通常需要 **1–5 秒**，包括：

1. **GGUF 記憶體映射**：~100–500 ms（取決於檔案大小）
2. **PCIe 上傳**：將權重傳輸到 GPU，約 200 ms–2 s
3. **WGSL 著色器編譯**：GPU 首次使用時編譯，約 500 ms–2 s（後續啟動更快，因為 GPU 驅動程式會快取）

使用 `GET /api/repro/queue` 探針來偵測服務就緒狀態，而非固定等待時間。

---

## 執行基準測試

### 內建基準命令

```bash
shimmy benchmark --model-path /path/to/model.gguf --tokens 100 --runs 5
```

輸出包括：平均吞吐量、TTFT、峰值 VRAM 使用量。

### GPU 資訊檢查

```bash
shimmy gpu-info
```

輸出範例：

```
GPU: NVIDIA GeForce RTX 3060
VRAM: 12288 MB total, 10842 MB available
Backend: Vulkan (via wgpu)
WebGPU limits: max_buffer_size=2147483648
```

---

## 效能調校建議

### 最大化吞吐量

- 使用 Q4_K_M 或 Q4_0 量化（在精度和速度之間取得最佳平衡）
- 將 `SHIMMY_MAX_CTX` 設定為實際需要的最小值
- 避免同時執行其他 GPU 密集型應用程式

### 減少 VRAM 佔用

- 降低 `SHIMMY_MAX_CTX`（KV 快取隨上下文線性增長）
- 使用更激進的量化（Q4_0 vs Q4_K_M）
- 選擇參數更少的模型

### CPU 回退

如果 GPU 不可用或 VRAM 不足，可以使用 llama.cpp CPU 路徑：

```bash
shimmy serve --legacy
```

CPU 推理速度約為 GPU 的 5–20 倍慢，但對於 1B 參數模型仍可達到 1–5 tokens/s。
