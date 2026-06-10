**Languages:** [English](Airframe-Engine) · [繁體中文](Airframe-Engine-zh-TW)

# Airframe 引擎

Airframe 是 Shimmy v2 的默认 GPU 推理后端，基于 WebGPU 构建，无需 CUDA 或 Vulkan SDK。

---

## 为什么选择 Airframe

| 特性 | Airframe | llama.cpp |
|------|----------|-----------|
| GPU 后端 | WebGPU（跨平台） | CUDA / Metal / Vulkan |
| 需要 SDK | 否（驱动即可） | 需要 CUDA Toolkit 或 Vulkan SDK |
| Windows 支持 | 开箱即用 | 需要 CUDA 或 Vulkan 安装 |
| macOS 支持 | Metal via WebGPU | Metal |
| 量化支持 | Q4_0, Q8_0, Q4_K, Q5_K, F16, F32 | 同样支持 |
| 首次令牌延迟 | 50–200 ms | 类似 |
| 吞吐量 | 与 llama.cpp 相当 | 基准 |
| 启动日志 | 详细结构化（`[ARCH_REGISTRY]` 等） | 有限 |

---

## 工作原理

### 步骤 1：模型加载

Shimmy 通过内存映射（mmap）读取 GGUF 文件，解析元数据（架构、词表、层数、注意力头配置）。加载期间不进行 CPU 反量化。

### 步骤 2：GPU 上传

张量通过 PCIe 总线上传到 GPU 显存。量化权重保持压缩格式（Q4_0、Q4_K 等），在 GPU 上按需实时反量化。

### 步骤 3：推理循环

每个生成步骤在 GPU 上执行完整的前向传播，包括：
- 令牌嵌入查找
- 每层的注意力计算（Q/K/V 投影、RoPE、Softmax）
- 前馈网络（FFN）
- 残差连接与层归一化

### 步骤 4：KV 缓存

KV（Key-Value）缓存存储每层已计算的注意力键值对，避免重复计算之前的令牌。缓存大小由上下文长度、层数和注意力头维度决定。

### 步骤 5：令牌采样

将 logit 输出转换为概率分布，根据 `temperature` 和 `top_p` 参数采样下一个令牌，重复直到达到停止条件。

---

## GPU 要求

Airframe 通过 WebGPU 抽象层支持主流 GPU：

| GPU 厂商 | 支持状态 | 说明 |
|---------|---------|------|
| NVIDIA | ✅ 完整支持 | 通过 DirectX 12（Windows）/ Vulkan（Linux） |
| AMD | ✅ 完整支持 | 通过 DirectX 12（Windows）/ Vulkan（Linux） |
| Intel 集成显卡 | ⚠️ 有限 | 显存有限，仅适合小模型 |
| Apple Silicon | ✅ 支持 | 通过 Metal via WebGPU |

**无需安装 CUDA Toolkit 或 Vulkan SDK**——操作系统自带的 GPU 驱动即可。

---

## 启动诊断

每次启动时 Airframe 会输出三组结构化日志，用于快速诊断问题。

### `[ARCH_REGISTRY]`

模型加载后立即输出，显示检测到的架构参数：

```
[ARCH_REGISTRY] arch=llama  layers=22  vocab=32000  kv_heads=4  head_dim=64
```

如果出现 `[ARCH_TENSOR_MISSING] REQUIRED`，说明模型缺少必需张量，推理结果不可信。

### `[VRAM_BUDGET]`

KV 缓存初始化后输出，显示显存分配情况：

```
[VRAM_BUDGET] kv_cache=360 MB  output_head=120 MB  tracked_total=1089 MB  limit=10500 MB
```

如果出现 `WARN`，说明显存分配超过上限，必须通过 `SHIMMY_MAX_CTX` 降低上下文长度。

---

## `[PREFILL_SANITY]` 质量信号

首次推理（预填充阶段）结束后输出，提供模型健康度的快速量化指标：

```
[PREFILL_SANITY] arch=llama  ctx=2048  kv_cache=360MB  top1_prob=0.42  ppl_est=12.4  norm=24.3  OK
```

| `ppl_est`（困惑度估计） | 解读 |
|----------------------|------|
| < 50 | 正常，模型工作正确 |
| 50–500 | 偏高，需关注但可能正常 |
| > 500 | 异常，几乎总是 VRAM 压力导致数值损坏 |

**诊断规则：** PPL > 500 时，先检查 `[VRAM_BUDGET]` 警告，不要浪费时间调查模板或架构问题。

---

## 旧版 llama.cpp 路径（历史存档）

llama.cpp 后端已在 v2.0 中移除，Airframe 是唯一的推理路径。

如需使用 llama.cpp，可检出历史存档标签：

```bash
git checkout archive/llama-cpp-era-v1.9.0
```

`--legacy` 标志和 `SHIMMY_ENGINE_BACKEND=llama` 已不再有效。

---

## ⚡ TurboShimmy INT4 KV 缓存

**Airframe v0.2.2 / Shimmy v2.1.0 新功能。** TurboShimmy 在 GPU 上将 KV 缓存从 F32 压缩为逐头向量 INT4，在 ctx≤2048 时实现约 **7 倍** KV 显存节省且无可测量质量损失。

```bash
# 启用 TurboShimmy
SHIMMY_KV_QUANT=int4 ./shimmy serve
./shimmy serve --kv-quant int4
```

**显存节省（ctx=2048）：**

| 模型 | F32 KV | INT4 KV | 节省 |
|---|---|---|---|
| TinyLlama 1.1B | 88 MB | ~13 MB | **约 7 倍** |
| Llama-3.2-3B | ~512 MB | ~72 MB | **约 7 倍** |

详细基准测试数据、架构说明和故障排查，请参阅专题页面 [TurboShimmy](TurboShimmy-zh-CN)。

> **注意：** `--legacy` 和 llama.cpp 后端已在 v2.0 中移除。如需 llama.cpp，请检出 `archive/llama-cpp-era-v1.9.0`。

---

## 当前限制

| 限制 | 说明 |
|------|------|
| 混合专家（MoE）模型 | 暂不支持，历史 llama.cpp 路径存档于 `archive/llama-cpp-era-v1.9.0` |
| 融合 QKV 注意力投影 | Phi-3 / Phi-3.5 系列使用融合 QKV 张量，v0.2.2 起已完整支持 |
| 超大模型 | 权重超过约 2.1 GB 时，缓冲区绑定可能失败（WebGPU 限制） |
| 并发请求 | 串行处理，不支持真正的并行推理 |
| 流式解码速度 | 受 GPU 显存带宽限制，小模型约 20–60 tokens/s |
