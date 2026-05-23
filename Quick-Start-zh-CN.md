<div align="center">

**Languages:** [English](Quick-Start) · [繁體中文](Quick-Start-zh-TW)

</div>

# 快速开始

在 30 秒内运行 Shimmy。

---

## 1. 下载预编译二进制文件

选择你的平台——所有版本均通过 WebGPU (wgpu) 自动检测 GPU：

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

**GPU 检测是全自动的。** Airframe 使用 wgpu 在你的硬件上找到最佳适配器。

---

## 2. 获取模型

将任意 `.gguf` 文件放到以下位置之一：

- `./models/your-model.gguf`
- 设置环境变量：`SHIMMY_BASE_GGUF=/path/to/your-model.gguf`
- 或直接放在 `~/Downloads/` — Shimmy 会自动发现

**还没有模型？** 推荐从 [Hugging Face](https://huggingface.co/bartowski/Llama-3.2-1B-Instruct-GGUF) 下载 Llama-3.2-1B-Instruct Q4_K_M（约 770 MB）。

---

## 3. 启动 Shimmy

```bash
./shimmy serve
```

完成！Shimmy 现在运行在 `http://localhost:11435`。

---

## 4. 连接你的工具

**VSCode Copilot:**
```json
{
  "github.copilot.advanced": {
    "serverUrl": "http://localhost:11435"
  }
}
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

**Cursor:** 将自定义端点设为 `http://localhost:11435`

**任意 OpenAI SDK：**
```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:11435/v1", api_key="unused")
response = client.chat.completions.create(
    model="your-model",
    messages=[{"role": "user", "content": "你好！"}]
)
```

---

## 5. 测试

```bash
# 列出可用模型
./shimmy list

# 使用 curl 测试
curl -X POST http://localhost:11435/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "your-model",
    "messages": [{"role": "user", "content": "你好！"}],
    "max_tokens": 50
  }'
```

---

## 常见问题

**找不到模型？**
```bash
./shimmy discover   # 查看 Shimmy 能找到什么
```

**端口已被占用？**
```bash
./shimmy serve --bind 127.0.0.1:11436
```

---

➡️ 下一步：[配置](Configuration-zh-CN) · [支持的模型](Supported-Models-zh-CN)
