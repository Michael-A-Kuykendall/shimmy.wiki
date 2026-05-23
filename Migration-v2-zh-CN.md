**Languages:** [English](Migration-v2) · [繁體中文](Migration-v2-zh-TW)

# 迁移到 v2

本页记录了从 Shimmy v1 升级到 v2 所需的更改。大多数用户只需更新一个环境变量并重新启动。

---

## TL;DR 变更对比

| 方面 | v1 | v2 |
|------|----|----|
| 默认引擎 | llama.cpp | Airframe（WebGPU） |
| 模型路径变量 | `SHIMMY_MODEL_PATH` | `SHIMMY_BASE_GGUF` |
| `--gpu-backend` 选项 | 有效 | 已忽略（Airframe 自动选择） |
| MoE 模型 | 支持 | 需要 `--legacy` |
| API 端点 | `/v1/chat/completions` | 不变 |
| GGUF 文件格式 | 兼容 | 不变 |

---

## 重大变更

### 1. 默认引擎从 llama.cpp 改为 Airframe

v2 默认使用 Airframe GPU 引擎（基于 WebGPU）。对于大多数模型，推理结果等效，但启动日志不同。

如果需要恢复到 llama.cpp：

```bash
shimmy serve --legacy
# 或
SHIMMY_ENGINE_BACKEND=legacy shimmy serve
```

### 2. `SHIMMY_BASE_GGUF` 现为必需

v1 允许通过多种变量名指定模型路径。v2 统一使用 `SHIMMY_BASE_GGUF`：

```bash
# v1（已废弃）
export SHIMMY_MODEL_PATH=/path/to/model.gguf

# v2（必须）
export SHIMMY_BASE_GGUF=/path/to/model.gguf
```

未设置此变量时，v2 会以错误退出而非静默使用默认值。

### 3. `--gpu-backend` 选项已被忽略

v1 支持 `--gpu-backend cuda`、`--gpu-backend vulkan` 等选项。v2 中 Airframe 自动通过 WebGPU 选择最佳 GPU 后端，该选项被忽略（不会报错，但无效）。

如果之前脚本中有 `--gpu-backend` 参数，可以直接删除。

### 4. MoE（混合专家）模型需要 `--legacy`

Airframe 尚不支持混合专家架构。如果使用的是 MoE 模型（如 Mixtral），需要添加 `--legacy`：

```bash
shimmy serve --legacy --model-path /path/to/mixtral.gguf
```

---

## 未变更的内容

以下内容在 v1 和 v2 之间保持完全兼容：

- **API 端点**：`/v1/chat/completions`、`/v1/models`、`/api/health` 格式不变
- **GGUF 文件**：v1 使用的所有 GGUF 文件在 v2 中继续有效
- **绑定地址**：`SHIMMY_BIND_ADDRESS` 和 `SHIMMY_PORT` 行为不变
- **流式格式**：SSE 响应格式（`data: {...}` / `data: [DONE]`）不变
- **`usage` 字段**：`prompt_tokens`、`completion_tokens`、`total_tokens` 不变
- **客户端代码**：所有 OpenAI SDK 兼容代码无需更改

---

## 升级步骤

1. **更新环境变量**

   将所有 `SHIMMY_MODEL_PATH` 替换为 `SHIMMY_BASE_GGUF`：

   ```bash
   # 旧
   export SHIMMY_MODEL_PATH=/models/llama.gguf
   # 新
   export SHIMMY_BASE_GGUF=/models/llama.gguf
   ```

2. **移除 `--gpu-backend` 参数**（如果存在）

   从启动脚本中删除 `--gpu-backend` 选项。

3. **检查是否使用 MoE 模型**

   如果使用 Mixtral 或其他 MoE 模型，添加 `--legacy`。

4. **验证 GPU 检测**

   ```bash
   shimmy gpu-info
   ```

   确认显示正确的 GPU 适配器，而非 CPU 回退。

5. **运行健康检查**

   ```bash
   shimmy serve &
   curl http://127.0.0.1:8080/api/health
   ```

---

## 回滚说明

如果 v2 出现问题，可以通过以下方式回退到 llama.cpp 行为：

```bash
SHIMMY_ENGINE_BACKEND=legacy shimmy serve
```

这会使 v2 二进制文件使用 llama.cpp 后端，行为与 v1 基本一致，同时保留 v2 的 API 改进。

完全回退到 v1 二进制：下载对应平台的 v1 发行版并替换二进制文件即可，API 端点完全兼容。
