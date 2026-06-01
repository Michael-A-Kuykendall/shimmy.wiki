**Languages:** [English](TurboShimmy) · [简体中文](TurboShimmy-zh-CN)

# ⚡ TurboShimmy — INT4 KV 快取壓縮

TurboShimmy 是 Shimmy **v2.1.0** 推出的純 GPU INT4 KV 快取壓縮系統。它透過 WGSL 計算著色器將 KV 快取從 32 位元浮點數壓縮為逐注意力頭向量的 4 位元整數——全程在 GPU 上完成，零 CPU 往返——在正常上下文長度下實現約 **7 倍**顯示記憶體縮減，且無可測量的品質損失。

**一行指令。約 7 倍 KV 顯存縮減。輸出品質不變。**

---

## 快速開始

```bash
# 啟用 TurboShimmy
SHIMMY_KV_QUANT=int4 ./shimmy serve

# 或透過命令列參數
./shimmy serve --kv-quant int4

# Windows / 舊型顯示卡：加上 --prefill-chunk 以防止長提示時 GPU TDR 重置
./shimmy serve --kv-quant int4 --prefill-chunk 8
```

---

## 為什麼重要

TurboShimmy 改變了消費級 GPU 的可用範圍：

| GPU 顯示記憶體 | 未啟用 TurboShimmy | 啟用後（`--kv-quant int4`） |
|---|---|---|
| 3 GB | 僅能執行 Llama-3.2-1B | **Llama-3.2-3B 可執行 ✅** |
| 4 GB | Llama-3.2-3B，ctx=2048（勉強） | **Llama-3.2-3B，ctx=8192 ✅** |
| 6 GB | 3B 模型，短上下文 | **7B 模型，合理上下文 ✅** |
| 8 GB | 7B 模型，短上下文 | **7B 模型，ctx 8K+ ✅** |

---

## 顯示記憶體節省

### 各模型對比（ctx = 2048）

由於壓縮比取決於注意力頭維度（每種架構固定），各模型均約為 7 倍節省。絕對節省量隨模型規模和上下文長度的增大而增大。

| 模型 | F32 KV 快取 | INT4 KV 快取 | 節省 |
|---|---|---|---|
| TinyLlama 1.1B（Q4_0） | 88 MB | ~13 MB | **約 7 倍** |
| Llama-3.2-1B（Q4_K_M） | ~128 MB | ~18 MB | **約 7 倍** |
| Llama-3.2-3B（Q4_K_M） | ~512 MB | ~72 MB | **約 7 倍** |
| phi-2（2.7B，Q4_K_M） | ~176 MB | ~25 MB | **約 7 倍** |
| Gemma-2-2B（Q4_K_M） | ~160 MB | ~23 MB | **約 7 倍** |

### 完整顯示記憶體預算（Llama-3.2-3B，ctx=2048）

| 組件 | F32 模式 | INT4 模式 |
|---|---|---|
| 模型權重 | ~1.9 GB | ~1.9 GB（不變） |
| KV 快取 | ~512 MB | **~72 MB** |
| **合計** | **~2.4 GB** | **~2.0 GB** |
| 最低顯示記憶體需求 | 3 GB（勉強） | **2.5 GB ✅** |

### 上下文長度縮放

KV 快取隨上下文線性增長，在更長上下文下節省更為顯著：

| 模型 | F32 KV @ 8192 | INT4 KV @ 8192 |
|---|---|---|
| Llama-3.2-3B | ~2.0 GB | **~288 MB** |
| Llama-3.2-1B | ~512 MB | **~73 MB** |

---

## 品質特性

TurboShimmy 採用**逐頭向量偏置 8 的 nibble INT4 編碼**。每個頭向量獨立量化，使用各自的縮放因子（`max_abs / 7.0`），因此量化誤差局限於單一頭向量，不會跨向量累積。

### 大海撈針基準測試（Llama-3.2-3B，ctx=2048）

| 插入深度 | F32 檢索準確率 | INT4 檢索準確率 | 差值 |
|---|---|---|---|
| 15% | 100% | 100% | **0%** |
| 50% | 100% | 100% | **0%** |
| 85% | 100% | 100% | **0%** |

**ctx≤2048 時零可測量檢索退化。** 對於超長上下文（>4096），可能存在輕微數值誤差累積——預設保留 F32。對品質要求嚴格的長上下文任務，不建議啟用 INT4。

完整基準資料見 Airframe 倉庫的 [`artifacts/`](https://github.com/Michael-A-Kuykendall/airframe/tree/master/artifacts) 目錄。

---

## 使用建議

| 情境 | 建議 |
|---|---|
| 4 GB 顯示卡執行 3B 模型 | `--kv-quant int4` — 通常是能否裝下的關鍵 |
| 7B 模型長上下文 | `--kv-quant int4` — 節省數百 MB |
| 短對話（ctx ≤ 2048） | `--kv-quant int4` — 安全，無品質損失 |
| 長文生成（ctx > 8192） | 預設 F32 — 保持最高品質 |
| 評測 / 評估管線 | F32 以確保可重現性 |
| Windows + 長提示 TDR 當機 | `--kv-quant int4 --prefill-chunk 8` |

---

## 工作原理

TurboShimmy 全程在 GPU 上執行，推理過程中零 CPU 往返。

1. **寫入路徑（注意力計算後）：** 每個 K/V 頭向量被 WGSL 計算著色器量化為 INT4 nibbles，並記錄該向量的最大絕對值作為 F32 縮放因子。

2. **儲存格式：** K 和 V 以打包 U32 陣列（每個 U32 儲存 8 個 nibbles）加 F32 縮放陣列（每個頭向量一個縮放值）的形式儲存，即約 7 倍壓縮的形態。

3. **讀取路徑（計算注意力分數前）：** 去量化著色器將 `nibbles × scale` 還原為 F32 值，之後以 F32 進行注意力計算。

4. **螺旋上下文滑動：** KV 快取滿載時，螺旋滑動直接在打包的 INT4 表示上操作，無需解壓縮。

WGSL 核心為 Airframe 引擎 `assets/` 目錄中的 `sh_kv_pack_int4.wgsl` 和 `sh_kv_unpack_int4.wgsl`。

---

## 設定參考

| 環境變數 | 命令列參數 | 預設值 | 說明 |
|---|---|---|---|
| `SHIMMY_KV_QUANT` | `--kv-quant` | `f32` | KV 快取量化：`f32`（預設）或 `int4`（TurboShimmy） |
| `SHIMMY_PREFILL_CHUNK` | `--prefill-chunk` | `64` | 每次 GPU 調度處理的提示 token 數。Windows 上若出現 TDR 重置，將此值調低至 8–16。 |

---

## 故障排查

**啟用 INT4 後輸出混亂或品質下降：**

先關閉 INT4（`SHIMMY_KV_QUANT=f32`）確認模型在預設模式下正常運作。如果 F32 正常而 INT4 有問題，請攜帶 `RUST_BACKTRACE=1` 日誌[提交 Issue](https://github.com/Michael-A-Kuykendall/shimmy/issues)。

**推理時出現 `[Airframe] GPU error:`：**

這是 Airframe v0.2.1 新增的錯誤處理器。表示某個著色器調度期間出現 GPU 驗證錯誤。提交錯誤回報時請附上完整錯誤文字。

**Windows GPU 重置 / TDR 當機：**

加上 `--prefill-chunk 8` 以減少每次調度的 GPU 工作量。GTX 10xx/16xx 等舊型顯示卡更容易觸發此問題，因為其 GPU 逾時視窗較短。

**INT4 時預填充變慢：**

每次預填充步驟需要在每層額外執行兩次 WGSL pass（打包 K 和 V）。大多數 GPU 上額外開銷小於 5%。如果預填充明顯變慢，可嘗試 `--prefill-chunk 32`（更大的區塊 = 更少的總調度次數）。

---

## 另請參閱

- [設定](Configuration-zh-TW) — 完整環境變數與命令列參考
- [Airframe 引擎](Airframe-Engine-zh-TW) — GPU 推理管線架構
- [效能](Performance-zh-TW) — 吞吐量與記憶體使用基準
- [故障排查](Troubleshooting-zh-TW) — GPU 錯誤、OOM、Windows TDR 修復
