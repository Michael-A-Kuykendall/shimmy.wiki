**Languages:** [English](Supported-Models) · [简体中文](Supported-Models-zh-CN)

# 支援的模型

Shimmy 直接執行 GGUF 格式的模型檔案。本頁列出了經過 GPU 數學驗證的模型，以及路線圖中計畫支援的更大模型。

---

## 本地驗證模型（GPU 數學已驗證）

以下模型已在 RTX 3060 12 GB 上完成量化驗證和推理冒煙測試：

v0.2.2 更新：Qwen2、Qwen3、Gemma 及 DeepSeek 系列現已完整支援。

| 檔案名稱 | 架構 | 大小 | 原生上下文 |
|--------|------|------|-----------|
| `TinyLlama-1.1B-Chat-v1.0.Q4_0.gguf` | llama | 609 MB | 2048 |
| `Llama-3.2-1B-Instruct-Q4_K_M.gguf` | llama | 771 MB | 131072 |
| `Llama-3.2-3B-Instruct-Q4_K_M.gguf` | llama | 1.9 GB | 131072 |
| `qwen2-0_5b-instruct-q4_k_m.gguf` | qwen2 | 379 MB | 32768 |
| `qwen2-1_5b-instruct-q4_k_m.gguf` | qwen2 | 940 MB | 32768 |
| `qwen2-7b-instruct-q4_k_m.gguf` | qwen2 | 4.5 GB | 32768 |
| `Qwen3-0.6B-Q4_K_M.gguf` | qwen3 | 378 MB | 32768 |
| `Qwen3-1.7B-Q4_K_M.gguf` | qwen3 | 1.2 GB | 32768 |
| `Qwen3-4B-Q4_K_M.gguf` | qwen3 | 2.4 GB | 32768 |
| `Qwen3-8B-Q4_K_M.gguf` | qwen3 | 4.8 GB | 32768 |
| `deepseek-llm-7b-chat.Q4_K_M.gguf` | llama | 4.0 GB | 4096 |
| `deepseek-coder-6.7b-instruct.Q4_K_M.gguf` | llama | 3.9 GB | 16384 |
| `gemma-2-2b-it-Q4_K_M.gguf` | gemma2 | 1.6 GB | 8192 |
| `gemma-2-9b-it-Q4_K_M.gguf` | gemma2 | 5.5 GB | 8192 |
| `phi-2.Q4_K_M.gguf` | phi2 | 1.7 GB | 2048 |
| `Phi-3.5-mini-instruct.Q4_K_M.gguf` | phi3 | 2.3 GB | 4096 |
| `starcoder2-3b-Q4_K_M.gguf` | starcoder2 | 1.8 GB | 16384 |
| `gpt2.Q4_K_M.gguf` | gpt2 | 108 MB | 僅補全，非指令模型 |

> **注意：** GPT-2 是補全模型，不遵循對話指令格式。

---

## 路線圖——超大型模型

以下模型需要專用雲端 GPU（>16 GB 顯存）進行驗證：

| 檔案名稱 | 狀態 | 說明 |
|--------|------|------|
| `mixtral-8x7b-instruct-v0.1.Q4_K_M.gguf` | 待驗證 | 約 26 GB，需雲端 GPU |
| `qwen2.5-coder-32b-instruct-q4_k_m.gguf` | 待驗證 | 約 19 GB，需雲端 GPU |

---

## 支援的量化類型

Shimmy 的 Airframe 引擎原生支援以下量化格式：

| 類型 | 精度 | 說明 |
|------|------|------|
| `F32` | 32 位元浮點 | 全精度，記憶體佔用最大 |
| `F16` | 16 位元浮點 | 半精度，記憶體減半 |
| `Q4_0` | 4 位元（塊量化） | 基礎 4-bit 量化，每塊 32 個值 |
| `Q8_0` | 8 位元（塊量化） | 8-bit 量化，精度與全精度接近 |
| `Q4_K` | 4 位元（超塊 K-quant） | 多級縮放，256 元素超塊 |
| `Q5_K` | 5 位元（超塊 K-quant） | 相同位元寬下品質更高 |

詳細說明請參閱 [量化](Quantization) 頁面。

---

## 支援的架構

| 架構名稱 | 代表模型 | 備註 |
|--------|---------|------|
| `llama` | TinyLlama, Llama-3.2, DeepSeek 系列 | 完整支援，包括 RoPE 縮放 |
| `qwen2` | Qwen2 0.5B–7B | ✅ v0.2.2 已完整支援 |
| `qwen3` | Qwen3 0.6B–8B | ✅ v0.2.2 已完整支援 |
| `gemma2` | Gemma-2 2B/9B | ✅ v0.2.2 已完整支援 |
| `phi2` | Phi-2 | 完整支援 |
| `phi3` | Phi-3, Phi-3.5 | ✅ v0.2.2 已完整支援 |
| `starcoder2` | StarCoder2-3B | 完整支援 |
| `gpt2` | GPT-2 | 僅補全，無對話模板 |

---

## VRAM 需求說明

模型 VRAM 佔用由兩部分組成：

1. **模型權重**：由量化類型決定（見上表）
2. **KV 快取**：隨上下文長度增長

對於 RTX 3060（12 GB VRAM），建議使用大小在 2 GB 以下的量化模型以獲得最佳效能。使用 `SHIMMY_MAX_CTX` 環境變數可以限制上下文大小，從而減少 KV 快取的 VRAM 佔用。

```bash
SHIMMY_MAX_CTX=4096 shimmy serve --model-path model.gguf
```

---

## 如何新增未支援的模型

Shimmy 在模型載入時會輸出結構化日誌，便於診斷新模型是否相容：

### `[ARCH_REGISTRY]` 日誌

伺服器啟動時輸出，顯示偵測到的架構資訊：

```
[ARCH_REGISTRY] arch=qwen2  layers=28  vocab=151936  kv_heads=8  head_dim=128
```

如果出現 `[ARCH_TENSOR_MISSING] REQUIRED`，說明模型缺少該架構所需的張量，輸出可能損壞。

### `[PREFILL_SANITY]` 品質訊號

首次推理後輸出，用於快速判斷模型是否正常運作：

```
[PREFILL_SANITY] arch=llama  ppl_est=12.4  norm=24.3  OK
```

| `ppl_est` 範圍 | 含義 |
|---------------|------|
| < 50 | 正常，模型運作正常 |
| 50–500 | 偏高，可能正常但需觀察 |
| > 500 | 異常，通常是 VRAM 壓力，請降低 `SHIMMY_MAX_CTX` |

PPL > 500 幾乎總是 VRAM 壓力導致的，而非模板或架構問題。請先檢查 `[VRAM_BUDGET]` 日誌。

---

## 下載 GGUF 檔案

Shimmy 不包含模型權重。建議從 [Hugging Face](https://huggingface.co) 下載 GGUF 格式檔案。搜尋模型名稱並篩選 `GGUF` 格式即可找到對應量化版本。
