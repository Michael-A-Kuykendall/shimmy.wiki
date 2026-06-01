**Languages:** [English](TurboShimmy) · [繁體中文](TurboShimmy-zh-TW)

# ⚡ TurboShimmy — INT4 KV 缓存压缩

TurboShimmy 是 Shimmy **v2.1.0** 推出的纯 GPU INT4 KV 缓存压缩系统。它通过 WGSL 计算着色器将 KV 缓存从 32 位浮点数压缩为逐注意力头向量的 4 位整数——全程在 GPU 上完成，零 CPU 往返——在正常上下文长度下实现约 **7 倍**显存缩减，且无可测量的质量损失。

**一行命令。约 7 倍 KV 显存缩减。输出质量不变。**

---

## 快速开始

```bash
# 启用 TurboShimmy
SHIMMY_KV_QUANT=int4 ./shimmy serve

# 或通过命令行参数
./shimmy serve --kv-quant int4

# Windows / 老旧显卡：添加 --prefill-chunk 以防止长提示时 GPU TDR 重置
./shimmy serve --kv-quant int4 --prefill-chunk 8
```

---

## 为什么重要

TurboShimmy 改变了消费级 GPU 的可用范围：

| GPU 显存 | 未启用 TurboShimmy | 启用后（`--kv-quant int4`） |
|---|---|---|
| 3 GB | 仅能运行 Llama-3.2-1B | **Llama-3.2-3B 可运行 ✅** |
| 4 GB | Llama-3.2-3B，ctx=2048（勉强） | **Llama-3.2-3B，ctx=8192 ✅** |
| 6 GB | 3B 模型，短上下文 | **7B 模型，合理上下文 ✅** |
| 8 GB | 7B 模型，短上下文 | **7B 模型，ctx 8K+ ✅** |

---

## 显存节省

### 各模型对比（ctx = 2048）

由于压缩比取决于注意力头维度（每种架构固定），各模型均约为 7 倍节省。绝对节省量随模型规模和上下文长度的增大而增大。

| 模型 | F32 KV | INT4 KV | 节省 |
|---|---|---|---|
| TinyLlama 1.1B（Q4_0） | 88 MB | ~13 MB | **约 7 倍** |
| Llama-3.2-1B（Q4_K_M） | ~128 MB | ~18 MB | **约 7 倍** |
| Llama-3.2-3B（Q4_K_M） | ~512 MB | ~72 MB | **约 7 倍** |
| phi-2（2.7B，Q4_K_M） | ~176 MB | ~25 MB | **约 7 倍** |
| Gemma-2-2B（Q4_K_M） | ~160 MB | ~23 MB | **约 7 倍** |

### 完整显存预算（Llama-3.2-3B，ctx=2048）

| 组件 | F32 模式 | INT4 模式 |
|---|---|---|
| 模型权重 | ~1.9 GB | ~1.9 GB（不变） |
| KV 缓存 | ~512 MB | **~72 MB** |
| **合计** | **~2.4 GB** | **~2.0 GB** |
| 最低显存要求 | 3 GB（勉强） | **2.5 GB ✅** |

### 上下文长度缩放

KV 缓存随上下文线性增长，在更长上下文下节省更为显著：

| 模型 | F32 KV @ 8192 | INT4 KV @ 8192 |
|---|---|---|
| Llama-3.2-3B | ~2.0 GB | **~288 MB** |
| Llama-3.2-1B | ~512 MB | **~73 MB** |

---

## 质量特性

TurboShimmy 采用**逐头向量偏置 8 的 nibble INT4 编码**。每个头向量独立量化，使用各自的缩放因子（`max_abs / 7.0`），因此量化误差局限于单个头向量，不会跨向量累积。

### 大海捞针基准（Llama-3.2-3B，ctx=2048）

| 插入深度 | F32 检索准确率 | INT4 检索准确率 | 差值 |
|---|---|---|---|
| 15% | 100% | 100% | **0%** |
| 50% | 100% | 100% | **0%** |
| 85% | 100% | 100% | **0%** |

**ctx≤2048 时零可测量检索退化。** 对于超长上下文（>4096），可能存在轻微数值误差累积——默认保留 F32。对质量要求严格的长上下文任务，不建议启用 INT4。

完整基准数据见 Airframe 仓库的 [`artifacts/`](https://github.com/Michael-A-Kuykendall/airframe/tree/master/artifacts) 目录。

---

## 使用建议

| 场景 | 建议 |
|---|---|
| 4 GB 显卡运行 3B 模型 | `--kv-quant int4` — 通常是能否装下的关键 |
| 7B 模型长上下文 | `--kv-quant int4` — 节省数百 MB |
| 短对话（ctx ≤ 2048） | `--kv-quant int4` — 安全，无质量损失 |
| 长文生成（ctx > 8192） | 默认 F32 — 保持最高质量 |
| 评测 / 评估管线 | F32 以确保可复现性 |
| Windows + 长提示 TDR 崩溃 | `--kv-quant int4 --prefill-chunk 8` |

---

## 工作原理

TurboShimmy 全程在 GPU 上运行，推理过程中零 CPU 往返。

1. **写入路径（注意力计算后）：** 每个 K/V 头向量被 WGSL 计算着色器量化为 INT4 nibbles，并记录该向量的最大绝对值作为 F32 缩放因子。

2. **存储格式：** K 和 V 以打包 U32 数组（每个 U32 存 8 个 nibbles）加 F32 缩放数组（每个头向量一个缩放值）的形式存储，即约 7 倍压缩的形态。

3. **读取路径（计算注意力分数前）：** 去量化着色器将 `nibbles × scale` 还原为 F32 值，之后以 F32 进行注意力计算。

4. **螺旋上下文滑动：** KV 缓存满载时，螺旋滑动直接在打包的 INT4 表示上操作，无需解压。

WGSL 内核为 Airframe 引擎 `assets/` 目录中的 `sh_kv_pack_int4.wgsl` 和 `sh_kv_unpack_int4.wgsl`。

---

## 配置参考

| 环境变量 | 命令行参数 | 默认值 | 说明 |
|---|---|---|---|
| `SHIMMY_KV_QUANT` | `--kv-quant` | `f32` | KV 缓存量化：`f32`（默认）或 `int4`（TurboShimmy） |
| `SHIMMY_PREFILL_CHUNK` | `--prefill-chunk` | `64` | 每次 GPU 调度处理的提示 token 数。Windows 上若出现 TDR 重置，将此值调低至 8–16。 |

---

## 故障排查

**启用 INT4 后输出混乱或质量下降：**

先关闭 INT4（`SHIMMY_KV_QUANT=f32`）确认模型在默认模式下正常工作。如果 F32 正常而 INT4 有问题，请携带 `RUST_BACKTRACE=1` 日志[提交 Issue](https://github.com/Michael-A-Kuykendall/shimmy/issues)。

**推理时出现 `[Airframe] GPU error:`：**

这是 Airframe v0.2.1 新增的错误处理器。表示某个着色器调度期间出现 GPU 验证错误。提交 bug 时请附上完整错误文本。

**Windows GPU 重置 / TDR 崩溃：**

添加 `--prefill-chunk 8` 以减少每次调度的 GPU 工作量。GTX 10xx/16xx 等老旧显卡更容易触发此问题，因为其 GPU 超时窗口较短。

**INT4 时预填充变慢：**

每次预填充步骤需要在每层额外执行两次 WGSL pass（打包 K 和 V）。大多数 GPU 上额外开销小于 5%。如果预填充明显变慢，可尝试 `--prefill-chunk 32`（更大的块 = 更少的总调度次数）。

---

## 另请参阅

- [配置](Configuration-zh-CN) — 完整环境变量与命令行参考
- [Airframe 引擎](Airframe-Engine-zh-CN) — GPU 推理管线架构
- [性能](Performance-zh-CN) — 吞吐量与内存使用基准
- [故障排查](Troubleshooting-zh-CN) — GPU 错误、OOM、Windows TDR 修复
