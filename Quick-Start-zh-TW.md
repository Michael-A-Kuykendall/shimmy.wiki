<div align="center">

**Languages:** [English](Quick-Start) · [简体中文](Quick-Start-zh-CN)

</div>

# 快速開始

在 30 秒內執行 Shimmy。

---

## 1. 下載預編譯二進位檔案

選擇您的平台——所有版本均透過 WebGPU (wgpu) 自動偵測 GPU：

```bash
# Windows x64
curl -L https://github.com/Michael-A-Kuykendall/shimmy-private/releases/latest/download/shimmy-windows-x86_64.exe -o shimmy.exe

# Linux x86_64
curl -L https://github.com/Michael-A-Kuykendall/shimmy-private/releases/latest/download/shimmy-linux-x86_64 -o shimmy && chmod +x shimmy

# macOS Apple Silicon (ARM64)
curl -L https://github.com/Michael-A-Kuykendall/shimmy-private/releases/latest/download/shimmy-macos-arm64 -o shimmy && chmod +x shimmy

# macOS Intel
curl -L https://github.com/Michael-A-Kuykendall/shimmy-private/releases/latest/download/shimmy-macos-intel -o shimmy && chmod +x shimmy

# Linux ARM64
curl -L https://github.com/Michael-A-Kuykendall/shimmy-private/releases/latest/download/shimmy-linux-aarch64 -o shimmy && chmod +x shimmy
```

**GPU 偵測為全自動。** Airframe 使用 wgpu 在您的硬體上找到最佳配接器。

---

## 2. 取得模型

將任意 `.gguf` 檔案放到以下其中一個位置：

- `./models/your-model.gguf`
- 設定環境變數：`SHIMMY_BASE_GGUF=/path/to/your-model.gguf`
- 或直接放在 `~/Downloads/` — Shimmy 會自動發現

**還沒有模型？** 推薦從 [Hugging Face](https://huggingface.co/bartowski/Llama-3.2-1B-Instruct-GGUF) 下載 Llama-3.2-1B-Instruct Q4_K_M（約 770 MB）。

---

## 3. 啟動 Shimmy

```bash
./shimmy serve
```

完成！Shimmy 現在執行於 `http://localhost:11435`。

---

## 4. 連接您的工具

**任意 OpenAI SDK（零修改）：**
```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:11435/v1", api_key="unused")
response = client.chat.completions.create(
    model="your-model",
    messages=[{"role": "user", "content": "你好！"}]
)
```

**VSCode Copilot:**
```json
{ "github.copilot.advanced": { "serverUrl": "http://localhost:11435" } }
```

**Continue.dev:**
```json
{
  "models": [{
    "title": "本地 Shimmy",
    "provider": "openai",
    "model": "your-model-name",
    "apiBase": "http://localhost:11435/v1"
  }]
}
```

**Cursor：** 將自訂端點設為 `http://localhost:11435`

---

## 5. 測試

```bash
# 列出已載入的模型
./shimmy list

# curl 快速測試
curl -X POST http://localhost:11435/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "your-model",
    "messages": [{"role": "user", "content": "你好！"}],
    "max_tokens": 50
  }'
```

---

## 常見問題

**找不到模型？**
```bash
./shimmy discover
```

**連接埠已被佔用？**
```bash
./shimmy serve --bind 127.0.0.1:11436
```

---

➡️ 下一步：[設定](Configuration-zh-TW) · [支援的模型](Supported-Models-zh-TW)
