**Languages:** [English](Supported-Models) · [简体中文](Supported-Models-zh-CN)

# 支援的模型

Shimmy 直接執行 GGUF 格式的模型檔案。本頁列出了經過 GPU 數學驗證的模型，以及路線圖中計畫支援的更大模型。

---

## 本地驗證模型（GPU 數學已驗證）

以下模型已在 RTX 3060 12 GB 上完成量化驗證和推理冒煙測試：

| 檔案名稱 | 架構 | 大小 | 原生上下文 |
|--------|------|------|-----------|
| `TinyLlama-1.1B-Chat-v1.0.Q4_0.gguf` | llama | 609 MB | 2048 |
| `Llama-3.2-1B-Instruct-Q4_K_M.gguf` | llama | 771 MB | 131072 |
| `Llama-3.2-3B-Instruct-Q4_K_M.gguf` | llama | 1.9 GB | 131072 |
| `phi-2.Q4_K_M.gguf` | phi2 | 1.7 GB | 2048 |
| `gemma-2-2b-it-Q4_K_M.gguf` | gemma2 | 1.6 GB | 8192 |
| `starcoder2-3b-Q4_K_M.gguf` | starcoder2 | 1.8 GB | 16384 |
| `gpt2.Q4_K_M.gguf` | gpt2 | 108 MB | 僅補全，非指令模型 |

> **注意：** GPT-2 是補全模型，不遵循對話指令格式。

---

## 路線圖中更大的模型

以下模型正在評估中，需要更多記憶體或待解決的架構問題：

| 檔案名稱 | 狀態 | 說明 |
|--------|------|------|
| `deepseek-coder-6.7b-instruct.Q4_K_M.gguf` | 待驗證 | 約 3.9 GB，需確認 VRAM 預算 |
| `deepseek-llm-7b-chat.Q4_K_M.gguf` | 待驗證 | 約 4.0 GB，需確認 VRAM 預算 |
| `qwen2-7b-instruct-q4_k_m.gguf` | 待驗證 | 約 4.4 GB，Qwen2 架構待完整驗證 |
| `Phi-3.5-mini-instruct.Q4_K_M.gguf` | 不支援 | 融合 QKV 注意力投影，伺服器會崩潰 |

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
| `llama` | TinyLlama, Llama-3.2 系列 | 完整支援，包括 RoPE 縮放 |
| `phi2` | Phi-2 | 完整支援 |
| `gemma2` | Gemma-2-2B | 完整支援 |
| `starcoder2` | StarCoder2-3B | 完整支援 |
| `gpt2` | GPT-2 | 僅補全，無對話模板 |
| `qwen2` | Qwen2 系列 | 基礎支援，7B 模型待驗證 |
| `phi3` | Phi-3 系列 | **不支援**：融合 QKV 張量會導致崩潰 |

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
