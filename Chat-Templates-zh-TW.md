**Languages:** [English](Chat-Templates) · [简体中文](Chat-Templates-zh-CN)

# 對話模板

對話模板將結構化的訊息清單（`system`、`user`、`assistant`）轉換為模型期望接收的原始文字格式。模板錯誤會導致輸出嚴重損壞——即使模型和權重完全正確。

---

## 什麼是對話模板

語言模型在訓練時接收的是特定格式的純文字，而非 JSON 訊息陣列。不同模型族使用不同的格式慣例。

例如，`[{"role":"user","content":"你好"}]` 在不同模板下會轉換為完全不同的字串。如果 Shimmy 使用了錯誤的模板，模型看到的就是格式錯誤的輸入，輸出會變成亂碼、重複文字或提前截斷。

---

## 自動偵測邏輯

Shimmy 在載入模型時透過以下步驟自動偵測模板：

1. 讀取 GGUF 中繼資料中的 `tokenizer.chat_template` 欄位（如果存在）
2. 根據偵測到的架構（arch）對應到已知模板
3. 回退至 ChatML（最廣泛相容的預設模板）

---

## ChatML 模板

ChatML 是最常見的對話模板格式，由 OpenAI 提出，被多種模型採用。

**格式：**

```
<|im_start|>system
{系統提示內容}<|im_end|>
<|im_start|>user
{使用者訊息}<|im_end|>
<|im_start|>assistant
```

**停止令牌：** `<|im_end|>`

**範例（Python）：**

```python
messages = [
    {"role": "system", "content": "你是一位有幫助的助手。"},
    {"role": "user", "content": "什麼是遞迴？"}
]
```

Shimmy 自動將此轉換為 ChatML 格式傳送給模型。

---

## Llama3 模板

Llama-3.x 系列使用獨特的特殊令牌格式。

**格式：**

```
<|begin_of_text|><|start_header_id|>system<|end_header_id|>

{系統提示}<|eot_id|><|start_header_id|>user<|end_header_id|>

{使用者訊息}<|eot_id|><|start_header_id|>assistant<|end_header_id|>

```

**停止令牌：** `<|eot_id|>`

**範例輸出（截斷後）：**

```
<|begin_of_text|><|start_header_id|>system<|end_header_id|>

你是一位有幫助的助手。<|eot_id|><|start_header_id|>user<|end_header_id|>

什麼是遞迴？<|eot_id|><|start_header_id|>assistant<|end_header_id|>

```

---

## 各模型使用的模板

| 模型 | 模板 | 自動偵測來源 |
|------|------|------------|
| TinyLlama-1.1B-Chat | ChatML | GGUF 中繼資料 |
| Llama-3.2-1B-Instruct | Llama3 | 架構 + 中繼資料 |
| Llama-3.2-3B-Instruct | Llama3 | 架構 + 中繼資料 |
| Phi-2 | ChatML | 架構預設 |
| Gemma-2-2B-IT | Gemma（類 ChatML） | GGUF 中繼資料 |
| StarCoder2-3B | 無（補全模型） | — |
| GPT-2 | 無（補全模型） | — |

---

## 系統提示支援

所有支援對話模板的模型均支援 `system` 角色訊息：

```json
{
  "messages": [
    {"role": "system", "content": "你是一位專注於 Python 的程式設計助手。只回答程式設計相關問題。"},
    {"role": "user", "content": "如何讀取檔案？"}
  ]
}
```

如果模型不支援系統提示（如 GPT-2），系統訊息將被忽略或合併到第一條使用者訊息中。

---

## 覆寫模板

在某些情況下，你可能需要手動指定模板。可以在請求體中使用 `template` 欄位（Shimmy 擴充欄位）：

```json
{
  "model": "local",
  "messages": [...],
  "template": "chatml"
}
```

可用值：`chatml`、`llama3`、`none`（原始補全，無模板處理）。

---

## 除錯模板問題

如果輸出出現亂碼、隨機語言切換或重複內容，首先檢查模板偵測是否正確。

### 檢查 `[ARCH_REGISTRY]` 日誌

啟用詳細日誌後（`SHIMMY_VERBOSE=1`），伺服器會在模型載入時輸出：

```
[ARCH_REGISTRY] arch=llama  layers=22  vocab=32000  chat_template=chatml
```

確認 `chat_template` 值符合預期。

### 檢查 `[PREFILL_SANITY]` 日誌

首次推理後輸出品質訊號：

```
[PREFILL_SANITY] arch=llama  ppl_est=12.4  norm=24.3  OK
```

| `ppl_est` 值 | 可能的模板診斷 |
|-------------|-------------|
| < 50 | 模板正確，輸出正常 |
| 50–200 | 模板可能不完全符合，但通常仍可用 |
| > 500 | 模板嚴重錯誤，或 VRAM 壓力，先檢查 `[VRAM_BUDGET]` |

> **注意：** PPL > 500 更常見的原因是 VRAM 壓力，而非模板問題。請先排除記憶體問題再調查模板。
