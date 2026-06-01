**Languages:** [English](Performance) · [繁體中文](Performance-zh-TW)

# 性能

本页提供在参考硬件（RTX 3060 12 GB）上测得的 Shimmy 性能数据。实际性能因 GPU、驱动版本和系统负载而异。

---

## 吞吐量

以下数据在 RTX 3060 12 GB、Windows 11、Airframe 后端条件下测得：

| 模型 | 量化 | 参数量 | 吞吐量（tokens/s） |
|------|------|--------|------------------|
| TinyLlama-1.1B-Chat | Q4_0 | 1.1B | 45–60 |
| Llama-3.2-1B-Instruct | Q4_K_M | 1B | 40–55 |
| Llama-3.2-3B-Instruct | Q4_K_M | 3B | 18–28 |
| Phi-2 | Q4_K_M | 2.7B | 20–30 |
| Gemma-2-2B-IT | Q4_K_M | 2B | 22–32 |

> 吞吐量范围反映不同提示长度和采样温度下的差异。

---

## 内存使用

### 默认（F32 KV 缓存）

**VRAM = 模型权重 + KV 缓存**

| 模型 | 权重大小 | KV cache @ 2048 | KV cache @ 8192 | 总计 @ 2048 | 总计 @ 8192 |
|------|---------|----------------|----------------|-----------|-----------|
| TinyLlama-1.1B | 609 MB | ~90 MB | ~360 MB | ~700 MB | ~970 MB |
| Llama-3.2-1B | 771 MB | ~100 MB | ~400 MB | ~871 MB | ~1.2 GB |
| Llama-3.2-3B | 1.9 GB | ~200 MB | ~800 MB | ~2.1 GB | ~2.7 GB |
| Phi-2 | 1.7 GB | ~180 MB | ~720 MB | ~1.9 GB | ~2.4 GB |
| Gemma-2-2B | 1.6 GB | ~160 MB | ~640 MB | ~1.8 GB | ~2.2 GB |

### ⚡ 使用 TurboShimmy INT4（`--kv-quant int4`）—— v2.1.0 新功能

**KV 缓存压缩约 7 倍，输出品质不变。**

| 模型 | 权重大小 | INT4 KV @ 2048 | INT4 KV @ 8192 | 总计 @ 2048 | 总计 @ 8192 |
|------|---------|----------------|----------------|-----------|-----------|
| TinyLlama-1.1B | 609 MB | **~13 MB** | **~52 MB** | **~622 MB** | **~661 MB** |
| Llama-3.2-1B | 771 MB | **~14 MB** | **~57 MB** | **~785 MB** | **~828 MB** |
| Llama-3.2-3B | 1.9 GB | **~29 MB** | **~115 MB** | **~1.93 GB** | **~2.02 GB** |
| Phi-2 | 1.7 GB | **~26 MB** | **~103 MB** | **~1.73 GB** | **~1.80 GB** |
| Gemma-2-2B | 1.6 GB | **~23 MB** | **~91 MB** | **~1.62 GB** | **~1.69 GB** |

> 单行命令启用：`SHIMMY_KV_QUANT=int4 shimmy serve`。小显存 GPU（如 4 GB）尤其实用。详见 [TurboShimmy](TurboShimmy-zh-CN)。

---

## 首次令牌时间（TTFT）

首次令牌时间是从发送请求到收到第一个生成令牌的时间。

| 提示长度 | 典型 TTFT |
|---------|----------|
| 短提示（< 100 tokens） | 50–200 ms |
| 中等提示（100–1000 tokens） | 200–1000 ms |
| 长提示（1000–4000 tokens） | 随令牌数线性增长 |

TTFT 随提示长度线性增长（预填充阶段）。流式响应中，用户看到第一个字符后，后续令牌以大致恒定速率到达。

---

## 启动时间

从运行 `shimmy serve` 到服务就绪，通常需要 **1–5 秒**，包括：

1. **GGUF 内存映射**：~100–500 ms（取决于文件大小）
2. **PCIe 上传**：将权重传输到 GPU，约 200 ms–2 s
3. **WGSL 着色器编译**：GPU 首次使用时编译，约 500 ms–2 s（后续启动更快，因为 GPU 驱动会缓存）

使用 `GET /api/repro/queue` 探针来检测服务就绪状态，而非固定等待时间。

---

## 运行基准测试

### 内置基准命令

```bash
shimmy benchmark --model-path /path/to/model.gguf --tokens 100 --runs 5
```

输出包括：平均吞吐量、TTFT、峰值 VRAM 使用量。

### GPU 信息检查

```bash
shimmy gpu-info
```

输出示例：

```
GPU: NVIDIA GeForce RTX 3060
VRAM: 12288 MB total, 10842 MB available
Backend: Vulkan (via wgpu)
WebGPU limits: max_buffer_size=2147483648
```

---

## 性能调优建议

### 最大化吞吐量

- 使用 Q4_K_M 或 Q4_0 量化（在精度和速度之间取得最佳平衡）
- 将 `SHIMMY_MAX_CTX` 设置为实际需要的最小值
- 避免同时运行其他 GPU 密集型应用

### 减少 VRAM 占用

- 降低 `SHIMMY_MAX_CTX`（KV 缓存随上下文线性增长）
- 使用更激进的量化（Q4_0 vs Q4_K_M）
- 选择参数更少的模型

### CPU 回退

如果 GPU 不可用或 VRAM 不足，可以使用 llama.cpp CPU 路径：

```bash
shimmy serve --legacy
```

CPU 推理速度约为 GPU 的 5–20 倍慢，但对于 1B 参数模型仍可达到 1–5 tokens/s。
