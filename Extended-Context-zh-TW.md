**Languages:** [English](Extended-Context) · [简体中文](Extended-Context-zh-CN)

# 延伸上下文

Shimmy 支援超過模型原生訓練上下文長度的推理，使用 YaRN 位置編碼縮放技術。

---

## 什麼是上下文視窗

上下文視窗是模型在生成回應時能夠「看到」的最大文字量，包括系統提示、對話記錄和目前輸入。

**令牌參考：**
- 每個令牌大約對應 0.75 個英文單詞
- 1000 個令牌 ≈ 750 個英文單詞，或約 3-4 段中文文字
- 2048 個令牌 ≈ 約 1500 個英文單詞

超出上下文視窗的內容會被截斷，模型無法看到。

---

## 如何設定上下文大小

使用 `SHIMMY_MAX_CTX` 環境變數覆寫預設上下文長度：

```bash
# 啟動時設定 8K 上下文
SHIMMY_MAX_CTX=8192 shimmy serve

# 或在命令列中
export SHIMMY_MAX_CTX=8192
shimmy serve
```

也可以在請求中透過 `max_tokens` 控制單次生成的最大令牌數（不等同於上下文大小）。

---

## YaRN 啟用條件

YaRN（Yet another RoPE extensioN）允許超出原生訓練上下文的推理。Shimmy 自動根據以下條件判斷是否啟用：

| 條件 | YaRN 狀態 |
|------|----------|
| `SHIMMY_MAX_CTX` ≤ 原生上下文長度 | 關閉，使用標準 RoPE |
| `SHIMMY_MAX_CTX` > 原生上下文長度 | 自動啟用 YaRN 縮放 |
| 模型架構不支援 YaRN | 回退至標準 RoPE，輸出品質可能下降 |

例如，TinyLlama 原生上下文為 2048。設定 `SHIMMY_MAX_CTX=4096` 時，YaRN 自動啟用。

---

## VRAM 成本

KV 快取是上下文延伸的主要 VRAM 消耗來源。其大小與上下文長度成正比。

### TinyLlama-1.1B（llama，22 層，KV heads=4，head dim=64）

| 上下文長度 | KV 快取 VRAM |
|-----------|------------|
| 2048 | ~90 MB |
| 4096 | ~180 MB |
| 8192 | ~360 MB |

### Llama-3.2-1B（llama，16 層，KV heads=8，head dim=64）

| 上下文長度 | KV 快取 VRAM |
|-----------|------------|
| 2048 | ~100 MB |
| 8192 | ~400 MB |
| 32768 | ~1.6 GB |

> **總 VRAM = 模型權重 + KV 快取**。例如 TinyLlama（609 MB 權重）在 8K 上下文下共需約 970 MB。

---

## SHIMMY_VRAM_LIMIT_MB 預算警告

Shimmy 在啟動時會檢查 KV 快取是否超出 VRAM 預算並輸出警告：

```
[VRAM_BUDGET] kv_cache=8960 MB  output_head=593 MB  tracked_total=9553 MB  limit=10500 MB
[VRAM_BUDGET] WARN: tracked allocations (9553 MB) exceed limit (10500 MB).
[VRAM_BUDGET] Suggest: set SHIMMY_MAX_CTX=896 to bring KV cache within budget.
```

出現 `WARN` 時，請按建議降低 `SHIMMY_MAX_CTX`，否則推理會產生亂碼輸出（由記憶體壓力導致，而非模型問題）。

---

## 品質預期

超出原生上下文訓練範圍時，模型品質會隨倍數增大而逐漸下降：

| 上下文倍數 | 相對原生上下文 | 品質預期 |
|-----------|-------------|---------|
| 1× | ≤ 原生長度 | 最佳，完整訓練範圍內 |
| 2× | 2× 原生長度 | 良好，YaRN 效果穩定 |
| 4× | 4× 原生長度 | 可接受，長程關聯可能弱化 |
| 8× | 8× 原生長度 | 實驗性，輸出可能不一致 |

建議優先選擇原生上下文較大的模型（如 Llama-3.2 系列支援 131072 令牌）來處理長上下文任務。

---

## 按使用場景推薦的上下文大小

| 使用場景 | 推薦上下文 | 說明 |
|---------|-----------|------|
| 簡單問答 | 2048 | 最節省 VRAM，速度最快 |
| 程式碼補全 | 4096–8192 | 足夠涵蓋大多數檔案 |
| 文件摘要 | 8192–32768 | 取決於文件長度 |
| 長對話 | 4096–8192 | 平衡上下文保留與資源消耗 |
| 針查（Needle-in-a-haystack）測試 | 模型原生上下文 | 使用原生長度獲得最可靠結果 |
