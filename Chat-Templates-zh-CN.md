**Languages:** [English](Chat-Templates) · [繁體中文](Chat-Templates-zh-TW)

# 聊天模板

聊天模板将结构化的消息列表（`system`、`user`、`assistant`）转换为模型期望接收的原始文本格式。模板错误会导致输出严重损坏——即使模型和权重完全正确。

---

## 什么是聊天模板

语言模型在训练时接收的是特定格式的纯文本，而非 JSON 消息数组。不同模型族使用不同的格式约定。

例如，`[{"role":"user","content":"你好"}]` 在不同模板下会转换为完全不同的字符串。如果 Shimmy 使用了错误的模板，模型看到的就是格式错误的输入，输出会变成乱码、重复文本或提前截断。

---

## 自动检测逻辑

Shimmy 在加载模型时通过以下步骤自动检测模板：

1. 读取 GGUF 元数据中的 `tokenizer.chat_template` 字段（如果存在）
2. 根据检测到的架构（arch）映射到已知模板
3. 回退到 ChatML（最广泛兼容的默认模板）

---

## ChatML 模板

ChatML 是最常见的聊天模板格式，由 OpenAI 提出，被多种模型采用。

**格式：**

```
<|im_start|>system
{系统提示内容}<|im_end|>
<|im_start|>user
{用户消息}<|im_end|>
<|im_start|>assistant
```

**停止令牌：** `<|im_end|>`

**示例（Python）：**

```python
messages = [
    {"role": "system", "content": "你是一位有帮助的助手。"},
    {"role": "user", "content": "什么是递归？"}
]
```

Shimmy 自动将此转换为 ChatML 格式发送给模型。

---

## Llama3 模板

Llama-3.x 系列使用独特的特殊令牌格式。

**格式：**

```
<|begin_of_text|><|start_header_id|>system<|end_header_id|>

{系统提示}<|eot_id|><|start_header_id|>user<|end_header_id|>

{用户消息}<|eot_id|><|start_header_id|>assistant<|end_header_id|>

```

**停止令牌：** `<|eot_id|>`

**示例输出（截断后）：**

```
<|begin_of_text|><|start_header_id|>system<|end_header_id|>

你是一位有帮助的助手。<|eot_id|><|start_header_id|>user<|end_header_id|>

什么是递归？<|eot_id|><|start_header_id|>assistant<|end_header_id|>

```

---

## 各模型使用的模板

| 模型 | 模板 | 自动检测来源 |
|------|------|------------|
| TinyLlama-1.1B-Chat | ChatML | GGUF 元数据 |
| Llama-3.2-1B-Instruct | Llama3 | 架构 + 元数据 |
| Llama-3.2-3B-Instruct | Llama3 | 架构 + 元数据 |
| Phi-2 | ChatML | 架构默认 |
| Gemma-2-2B-IT | Gemma（类 ChatML） | GGUF 元数据 |
| StarCoder2-3B | 无（补全模型） | — |
| GPT-2 | 无（补全模型） | — |

---

## 系统提示支持

所有支持聊天模板的模型均支持 `system` 角色消息：

```json
{
  "messages": [
    {"role": "system", "content": "你是一位专注于 Python 的编程助手。只回答编程相关问题。"},
    {"role": "user", "content": "如何读取文件？"}
  ]
}
```

如果模型不支持系统提示（如 GPT-2），系统消息将被忽略或合并到第一条用户消息中。

---

## 覆盖模板

在某些情况下，你可能需要手动指定模板。可以在请求体中使用 `template` 字段（Shimmy 扩展字段）：

```json
{
  "model": "local",
  "messages": [...],
  "template": "chatml"
}
```

可用值：`chatml`、`llama3`、`none`（原始补全，无模板处理）。

---

## 调试模板问题

如果输出出现乱码、随机语言切换或重复内容，首先检查模板检测是否正确。

### 检查 `[ARCH_REGISTRY]` 日志

启用详细日志后（`SHIMMY_VERBOSE=1`），服务器会在模型加载时输出：

```
[ARCH_REGISTRY] arch=llama  layers=22  vocab=32000  chat_template=chatml
```

确认 `chat_template` 值符合预期。

### 检查 `[PREFILL_SANITY]` 日志

首次推理后输出质量信号：

```
[PREFILL_SANITY] arch=llama  ppl_est=12.4  norm=24.3  OK
```

| `ppl_est` 值 | 可能的模板诊断 |
|-------------|-------------|
| < 50 | 模板正确，输出正常 |
| 50–200 | 模板可能不完全匹配，但通常仍可用 |
| > 500 | 模板严重错误，或 VRAM 压力，先检查 `[VRAM_BUDGET]` |

> **注意：** PPL > 500 更常见的原因是 VRAM 压力，而非模板问题。请先排除内存问题再调查模板。
