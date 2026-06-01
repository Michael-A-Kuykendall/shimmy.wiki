**Languages:** [English](Troubleshooting) · [繁體中文](Troubleshooting-zh-TW)

# 故障排查

---

## 首先：启用详细日志

在报告任何问题之前，请先启用详细日志以获取完整信息：

```bash
RUST_BACKTRACE=1 SHIMMY_VERBOSE=1 shimmy serve
```

这会启用：
- `[ARCH_REGISTRY]`：模型架构检测结果
- `[VRAM_BUDGET]`：显存分配情况
- `[PREFILL_SANITY]`：首次推理质量信号
- Rust 崩溃时的完整堆栈跟踪

---

## 服务器无法启动

### 端口冲突（`Address already in use`）

**症状：** 服务器报错 `Address already in use (os error 98)` 或类似错误。

**Linux / macOS 修复：**

```bash
# 查找占用 8080 端口的进程
lsof -i :8080
# 终止该进程
kill -9 <PID>
```

**Windows 修复（PowerShell）：**

```powershell
netstat -ano | findstr :8080
# 找到 PID 后终止
taskkill /PID <PID> /F
```

或者改用其他端口：

```bash
SHIMMY_PORT=9000 shimmy serve
```

---

## 找不到模型

**症状：** 启动时报错 `Model file not found` 或 `SHIMMY_BASE_GGUF is not set`。

**解决方法：**

1. 确保设置了 `SHIMMY_BASE_GGUF` 环境变量：
   ```bash
   export SHIMMY_BASE_GGUF=/path/to/your/model.gguf
   ```

2. 使用 `shimmy discover` 查看模型搜索路径：
   ```bash
   shimmy discover
   ```

3. 使用 `shimmy list` 确认 Shimmy 能找到你的 GGUF 文件：
   ```bash
   shimmy list
   ```

模型搜索路径（按优先级排序）：
- `SHIMMY_BASE_GGUF` 环境变量
- 当前目录 `./`
- `~/.shimmy/models/`
- `~/.local/share/shimmy/models/`（Linux）
- `~/Library/Application Support/shimmy/models/`（macOS）
- `%APPDATA%\shimmy\models\`（Windows）

---

## 找不到 GPU 适配器

**症状：** 启动时报错 `No suitable GPU adapter found` 或 `wgpu error`。

**Linux（安装 Vulkan）：**

```bash
# Ubuntu / Debian
sudo apt install libvulkan1 vulkan-tools

# Fedora
sudo dnf install vulkan-loader vulkan-tools
```

**Windows：** 更新显卡驱动至最新版本。Airframe 使用 DirectX 12，通常随驱动自动安装。

**CPU 回退（无 GPU 时）：**

```bash
shimmy serve --legacy
```

llama.cpp 后端支持纯 CPU 推理，但速度会慢很多。

---

## 生成问题

### 输出乱码或随机语言切换

通常是聊天模板检测错误，或 VRAM 压力导致数值损坏。

**排查步骤：**

1. 检查 `[PREFILL_SANITY]` 日志中的 `ppl_est`：
   - `ppl_est > 500`：VRAM 压力。先降低 `SHIMMY_MAX_CTX`。
   - `ppl_est < 50` 但输出仍异常：模板问题，检查 `[ARCH_REGISTRY]` 中的 `chat_template`。

2. 降低上下文以排除 VRAM 问题：
   ```bash
   SHIMMY_MAX_CTX=2048 shimmy serve
   ```

### 输出重复

模型进入重复循环通常是温度设置问题或停止令牌处理异常。

```json
{
  "temperature": 0.7,
  "top_p": 0.95
}
```

避免 `temperature=0.0` 配合复杂问题（贪心解码可能在某些情况下产生重复）。

---

## 输出过早截断

**症状：** 响应在完成前被切断。

增大请求中的 `max_tokens`：

```json
{
  "max_tokens": 1024
}
```

默认值为 256。长文本生成任务需要更大的值。

---

## 上下文太短

**症状：** 历史消息被忽略，或收到上下文溢出相关错误。

```bash
SHIMMY_MAX_CTX=8192 shimmy serve
```

注意增大上下文会消耗更多 VRAM。查看 `[VRAM_BUDGET]` 日志确认是否在预算内。

---

## 性能问题

### 首次响应很慢

GPU 需要预热（着色器编译和 GPU 状态初始化）。第一次请求通常比后续请求慢 2-5 秒。这是正常现象。

### 流式输出速度慢

检查 GPU 是否被正确使用：

```bash
shimmy gpu-info
```

如果显示 `backend: cpu`，说明 GPU 未被识别，请检查驱动和 Vulkan 安装。

---

## 平台特定问题

### Windows：DLL 缺失

**症状：** 启动时报错 `The code execution cannot proceed because xxx.dll was not found`。

安装 [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)（x64 版本）。

### macOS：未验证的开发者

**症状：** macOS 阻止运行并提示"无法验证开发者"。

```bash
xattr -cr ./shimmy
```

### Linux：GLIBC 版本过旧

**症状：** 报错 `GLIBC_2.xx not found`。

预编译二进制需要较新版本的 GLIBC。建议从源码编译：

```bash
cargo build --release --bin shimmy
```

---

## 提 Issue 时需要包含的信息

提交 GitHub Issue 时，请提供以下信息：

1. **操作系统和版本**（如 Ubuntu 22.04、Windows 11）
2. **GPU 型号和驱动版本**（`shimmy gpu-info` 输出）
3. **Shimmy 版本**（`shimmy --version` 输出）
4. **完整错误日志**（启用 `RUST_BACKTRACE=1 SHIMMY_VERBOSE=1`）
5. **使用的 GGUF 文件名**
6. **`SHIMMY_MAX_CTX` 设置**（如有）
7. **复现步骤**

---

## TurboShimmy（INT4 KV）问题

### 启用 INT4 后输出乱码或重复

**症状：** 生成内容乱码、重复卡顿或明显质量下降。

**诊断：** 关闭 INT4 对比：

```bash
# 不设置 SHIMMY_KV_QUANT，正常运行
shimmy serve
```

如果关闭 INT4 后正常，请[提交 Issue](https://github.com/Michael-A-Kuykendall/shimmy/issues)并附上 `shimmy gpu-info` 输出。

### Windows GPU TDR 重置（黑屏 / 驱动崩溃）

**症状：** Windows 在预填充期间重置 GPU 驱动。

**修复：** 启用预填充分块：

```bash
SHIMMY_KV_QUANT=int4 shimmy serve --prefill-chunk 8
```

将整个预填充过程分为小块，避免运行过长。也可设置环境变量：`SHIMMY_PREFILL_CHUNK=8`。

### GPU 错误处理器输出

**症状：** 日志显示 GPU 错误但服务仍在运行。

**说明：** 这是预期行为。Airframe 配置了错误渐进处理器——GPU 错误会被记录，服务会尝试恢复而非直接崩溃。频繁出现同一错误才需要处理。

### 预填充速度明显变慢

**原因：** 设置 `--prefill-chunk 8` 开错了 GPU 流水线。在 Linux 上不需要此限制时，可使用 `--prefill-chunk 32` 平衡稳定性与速度。
