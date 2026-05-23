**Languages:** [简体中文](Quantization-zh-CN) · [繁體中文](Quantization-zh-TW)

# Quantization

Quantization compresses model weights from high-precision floating-point numbers to low-bit integers, trading a small accuracy loss for a large reduction in memory use.

---

## Why Quantization

A model with 1 billion (1B) parameters in F32 (32-bit float) format requires approximately **4 GB of VRAM**:

$$\text{memory} = 1{,}000{,}000{,}000 \times 4\text{ bytes} = 4\text{ GB}$$

Most consumer GPUs have 8–12 GB of VRAM and cannot hold both the model weights and the KV cache at full precision for typical context lengths.

Quantization represents each weight with fewer bits. The resulting accuracy difference is negligible for most conversational and coding tasks, while memory savings are dramatic.

---

## Block Quantization: Q4_0 and Q8_0

Q4_0 and Q8_0 are the simplest quantization formats. Weights are processed in **blocks of 32 values**. Each block stores the quantized integers together with a single F16 scale factor.

**Dequantization formula:**

$$\text{value} = \text{scale} \times (q - \text{offset})$$

Where $q$ is the stored integer, $\text{scale}$ is the per-block floating-point scale factor, and $\text{offset}$ centers the unsigned integers around zero (= 8 for Q4_0, = 0 for Q8_0).

| Type | Bits / weight | Compression vs F32 | Best for |
|------|--------------|-------------------|----------|
| Q4_0 | 4.5 bits | ~7× | Tight VRAM budgets; prioritize size |
| Q8_0 | 8.5 bits | ~3.7× | Near-F16 accuracy when VRAM allows |

---

## K-Quant Superblocks: Q4_K and Q5_K

K-quant formats use **256-element superblocks** with multi-level scaling. Each superblock is divided into 8 sub-blocks of 32 elements. Each sub-block has its own scale factor, and the superblock also stores a global minimum offset.

**Dequantization formula (K-quant):**

$$\text{value} = d \times q - m$$

Where $d$ is the sub-block scale, $q$ is the quantized integer, and $m$ is the superblock minimum offset.

The multi-level scaling lets K-quant formats more accurately capture the local distribution of weights. At the same nominal bit width, Q4_K produces noticeably better output quality than Q4_0.

---

## What is Q4_K_M?

`Q4_K_M` is a **mixed-precision format**, not a single quantization type:

- **Most layers** are quantized with Q4_K (4-bit K-quant)
- **Sensitive layers** (attention projections, embedding, output head) are automatically stored at Q5_K or Q6_K (higher precision)

The "M" (mixed) strategy preserves accuracy in the most impactful weights at a cost of roughly 5–10% more memory versus a uniform Q4_K file. In practice, Q4_K_M output quality is close to Q5_K_M while using less VRAM.

Shimmy handles the mixed-precision logic automatically when loading a Q4_K_M file — no user configuration needed.

---

## Quantization Selection Guide

| VRAM budget | Model size | Recommended | Notes |
|------------|-----------|-------------|-------|
| < 2 GB | 1B params | Q4_0 or Q4_K_M | Minimum footprint |
| 2–4 GB | 1–3B params | Q4_K_M | Best accuracy/size ratio |
| 4–8 GB | 3–7B params | Q4_K_M or Q5_K_M | Depends on available VRAM |
| 8–12 GB | 7B params | Q4_K_M | Recommended for 7B models |
| > 12 GB | 13B+ params | Q4_K_M or Q6_K | High-end GPU |

**General recommendations:**
- Everyday use: **Q4_K_M** — best balance of accuracy and speed
- Smallest footprint: **Q4_0**
- Highest accuracy (when VRAM allows): **Q8_0**

Changing quantization requires only swapping the GGUF file — no code or configuration changes needed.
