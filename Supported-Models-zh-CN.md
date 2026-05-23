**Languages:** [English](Supported-Models) · [繁體中文](Supported-Models-zh-TW)

# 支持的模型

Shimmy 直接运行 GGUF 格式的模型文件。本页列出了经过 GPU 数学验证的模型，以及路线图中计划支持的更大模型。

---

## 本地验证模型（GPU 数学已验证）

以下模型已在 RTX 3060 12 GB 上完成量化验证和推理冒烟测试：

| 文件名 | 架构 | 大小 | 原生上下文 |
|--------|------|------|-----------|
| `TinyLlama-1.1B-Chat-v1.0.Q4_0.gguf` | llama | 609 MB | 2048 |
| `Llama-3.2-1B-Instruct-Q4_K_M.gguf` | llama | 771 MB | 131072 |
| `Llama-3.2-3B-Instruct-Q4_K_M.gguf` | llama | 1.9 GB | 131072 |
| `phi-2.Q4_K_M.gguf` | phi2 | 1.7 GB | 2048 |
| `gemma-2-2b-it-Q4_K_M.gguf` | gemma2 | 1.6 GB | 8192 |
| `starcoder2-3b-Q4_K_M.gguf` | starcoder2 | 1.8 GB | 16384 |
| `gpt2.Q4_K_M.gguf` | gpt2 | 108 MB | 仅补全，非指令模型 |

> **注意：** GPT-2 是补全模型，不遵循聊天指令格式。

---

## 路线图中更大的模型

以下模型正在评估中，需要更多 VRAM 或待解决的架构问题：

| 文件名 | 状态 | 说明 |
|--------|------|------|
| `deepseek-coder-6.7b-instruct.Q4_K_M.gguf` | 待验证 | 约 3.9 GB，需确认 VRAM 预算 |
| `deepseek-llm-7b-chat.Q4_K_M.gguf` | 待验证 | 约 4.0 GB，需确认 VRAM 预算 |
| `qwen2-7b-instruct-q4_k_m.gguf` | 待验证 | 约 4.4 GB，Qwen2 架构待完整验证 |
| `Phi-3.5-mini-instruct.Q4_K_M.gguf` | 不支持 | 融合 QKV 注意力投影，服务器会崩溃 |

---

## 支持的量化类型

Shimmy 的 Airframe 引擎原生支持以下量化格式：

| 类型 | 精度 | 说明 |
|------|------|------|
| `F32` | 32 位浮点 | 全精度，内存占用最大 |
| `F16` | 16 位浮点 | 半精度，内存减半 |
| `Q4_0` | 4 位（块量化） | 基础 4-bit 量化，每块 32 个值 |
| `Q8_0` | 8 位（块量化） | 8-bit 量化，精度与全精度接近 |
| `Q4_K` | 4 位（超块 K-quant） | 多级缩放，256 元素超块 |
| `Q5_K` | 5 位（超块 K-quant） | 相同位宽下质量更高 |

详细说明请参阅 [量化](Quantization) 页面。

---

## 支持的架构

| 架构名 | 代表模型 | 备注 |
|--------|---------|------|
| `llama` | TinyLlama, Llama-3.2 系列 | 完整支持，包括 RoPE 缩放 |
| `phi2` | Phi-2 | 完整支持 |
| `gemma2` | Gemma-2-2B | 完整支持 |
| `starcoder2` | StarCoder2-3B | 完整支持 |
| `gpt2` | GPT-2 | 仅补全，无聊天模板 |
| `qwen2` | Qwen2 系列 | 基础支持，7B 模型待验证 |
| `phi3` | Phi-3 系列 | **不支持**：融合 QKV 张量会导致崩溃 |

---

## VRAM 需求说明

模型 VRAM 占用由两部分组成：

1. **模型权重**：由量化类型决定（见上表）
2. **KV 缓存**：随上下文长度增长

对于 RTX 3060（12 GB VRAM），推荐使用大小在 2 GB 以下的量化模型以获得最佳性能。使用 `SHIMMY_MAX_CTX` 环境变量可以限制上下文大小，从而减少 KV 缓存的 VRAM 占用。

```bash
SHIMMY_MAX_CTX=4096 shimmy serve --model-path model.gguf
```

---

## 如何添加未支持的模型

Shimmy 在模型加载时会输出结构化日志，便于诊断新模型是否兼容：

### `[ARCH_REGISTRY]` 日志

服务器启动时输出，显示检测到的架构信息：

```
[ARCH_REGISTRY] arch=qwen2  layers=28  vocab=151936  kv_heads=8  head_dim=128
```

如果出现 `[ARCH_TENSOR_MISSING] REQUIRED`，说明模型缺少该架构所需的张量，输出可能损坏。

### `[PREFILL_SANITY]` 质量信号

首次推理后输出，用于快速判断模型是否正常工作：

```
[PREFILL_SANITY] arch=llama  ppl_est=12.4  norm=24.3  OK
```

| `ppl_est` 范围 | 含义 |
|---------------|------|
| < 50 | 正常，模型工作正常 |
| 50–500 | 偏高，可能正常但需观察 |
| > 500 | 异常，通常是 VRAM 压力，请降低 `SHIMMY_MAX_CTX` |

PPL > 500 几乎总是 VRAM 压力导致的，而非模板或架构问题。请先检查 `[VRAM_BUDGET]` 日志。

---

## 下载 GGUF 文件

Shimmy 不包含模型权重。推荐从 [Hugging Face](https://huggingface.co) 下载 GGUF 格式文件。搜索模型名称并筛选 `GGUF` 格式即可找到对应量化版本。
