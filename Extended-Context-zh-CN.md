**Languages:** [English](Extended-Context) · [繁體中文](Extended-Context-zh-TW)

# 扩展上下文

Shimmy 支持超过模型原生训练上下文长度的推理，使用 YaRN 位置编码缩放技术。

---

## 什么是上下文窗口

上下文窗口是模型在生成响应时能够"看到"的最大文本量，包括系统提示、对话历史和当前输入。

**令牌参考：**
- 每个令牌大约对应 0.75 个英文单词
- 1000 个令牌 ≈ 750 个英文单词，或约 3-4 段中文文本
- 2048 个令牌 ≈ 约 1500 个英文单词

超出上下文窗口的内容会被截断，模型无法看到。

---

## 如何设置上下文大小

使用 `SHIMMY_MAX_CTX` 环境变量覆盖默认上下文长度：

```bash
# 启动时设置 8K 上下文
SHIMMY_MAX_CTX=8192 shimmy serve

# 或在命令行中
export SHIMMY_MAX_CTX=8192
shimmy serve
```

也可以在请求中通过 `max_tokens` 控制单次生成的最大令牌数（不等同于上下文大小）。

---

## YaRN 启用条件

YaRN（Yet another RoPE extensioN）允许超出原生训练上下文的推理。Shimmy 自动根据以下条件判断是否启用：

| 条件 | YaRN 状态 |
|------|----------|
| `SHIMMY_MAX_CTX` ≤ 原生上下文长度 | 关闭，使用标准 RoPE |
| `SHIMMY_MAX_CTX` > 原生上下文长度 | 自动启用 YaRN 缩放 |
| 模型架构不支持 YaRN | 回退到标准 RoPE，输出质量可能下降 |

例如，TinyLlama 原生上下文为 2048。设置 `SHIMMY_MAX_CTX=4096` 时，YaRN 自动启用。

---

## VRAM 成本

KV 缓存是上下文扩展的主要 VRAM 消耗来源。其大小与上下文长度成正比。

### TinyLlama-1.1B（llama，22 层，KV heads=4，head dim=64）

| 上下文长度 | KV 缓存 VRAM |
|-----------|------------|
| 2048 | ~90 MB |
| 4096 | ~180 MB |
| 8192 | ~360 MB |

### Llama-3.2-1B（llama，16 层，KV heads=8，head dim=64）

| 上下文长度 | KV 缓存 VRAM |
|-----------|------------|
| 2048 | ~100 MB |
| 8192 | ~400 MB |
| 32768 | ~1.6 GB |

> **总 VRAM = 模型权重 + KV 缓存**。例如 TinyLlama（609 MB 权重）在 8K 上下文下共需约 970 MB。

---

## SHIMMY_VRAM_LIMIT_MB 预算警告

Shimmy 在启动时会检查 KV 缓存是否超出 VRAM 预算并输出警告：

```
[VRAM_BUDGET] kv_cache=8960 MB  output_head=593 MB  tracked_total=9553 MB  limit=10500 MB
[VRAM_BUDGET] WARN: tracked allocations (9553 MB) exceed limit (10500 MB).
[VRAM_BUDGET] Suggest: set SHIMMY_MAX_CTX=896 to bring KV cache within budget.
```

出现 `WARN` 时，请按建议降低 `SHIMMY_MAX_CTX`，否则推理会产生乱码输出（由内存压力导致，而非模型问题）。

---

## 质量预期

超出原生上下文训练范围时，模型质量会随倍数增大而逐渐下降：

| 上下文倍数 | 相对原生上下文 | 质量预期 |
|-----------|-------------|---------|
| 1× | ≤ 原生长度 | 最佳，完整训练范围内 |
| 2× | 2× 原生长度 | 良好，YaRN 效果稳定 |
| 4× | 4× 原生长度 | 可接受，长程关联可能弱化 |
| 8× | 8× 原生长度 | 实验性，输出可能不一致 |

建议优先选择原生上下文较大的模型（如 Llama-3.2 系列支持 131072 令牌）来处理长上下文任务。

---

## 按使用场景推荐的上下文大小

| 使用场景 | 推荐上下文 | 说明 |
|---------|-----------|------|
| 简单问答 | 2048 | 最节省 VRAM，速度最快 |
| 代码补全 | 4096–8192 | 足够覆盖大多数文件 |
| 文档摘要 | 8192–32768 | 取决于文档长度 |
| 长对话 | 4096–8192 | 平衡上下文保留与资源消耗 |
| 针查（Needle-in-a-haystack）测试 | 模型原生上下文 | 使用原生长度获得最可靠结果 |
