**Languages:** [English](Installation) · [繁體中文](Installation-zh-TW)

# 安装

---

## 系统要求

| 要求 | 最低配置 |
|------|---------|
| 操作系统 | Windows 10/11、macOS 12+、Linux（GLIBC 2.31+） |
| GPU | 支持 DirectX 12（Windows）、Vulkan（Linux）或 Metal（macOS）的 GPU |
| 显存（VRAM） | 约 800 MB（运行最小模型 TinyLlama Q4_0） |
| 内存（RAM） | 4 GB+（推荐 8 GB+） |
| 磁盘空间 | Shimmy 本身约 50 MB；模型文件另计 |

> **提示：** 集成显卡（Intel/AMD 核显）通常可以运行 1B 参数模型，但速度较慢。

---

## 方式一：下载预编译二进制（推荐）

这是最简单的安装方式，无需配置 Rust 编译环境。

**Linux（x86_64）：**
```bash
curl -L https://github.com/shimmy-ai/shimmy/releases/latest/download/shimmy-linux-x86_64.tar.gz | tar xz
```

**Linux（ARM64）：**
```bash
curl -L https://github.com/shimmy-ai/shimmy/releases/latest/download/shimmy-linux-aarch64.tar.gz | tar xz
```

**macOS（Apple Silicon）：**
```bash
curl -L https://github.com/shimmy-ai/shimmy/releases/latest/download/shimmy-macos-aarch64.tar.gz | tar xz
```

**macOS（Intel）：**
```bash
curl -L https://github.com/shimmy-ai/shimmy/releases/latest/download/shimmy-macos-x86_64.tar.gz | tar xz
```

**Windows（PowerShell）：**
```powershell
Invoke-WebRequest -Uri "https://github.com/shimmy-ai/shimmy/releases/latest/download/shimmy-windows-x86_64.zip" -OutFile shimmy.zip
Expand-Archive shimmy.zip -DestinationPath .
```

---

## 方式二：从源码编译

需要 **Rust 1.70 或更高版本**。如未安装 Rust，请先访问 [rustup.rs](https://rustup.rs)。

```bash
git clone https://github.com/shimmy-ai/shimmy.git
cd shimmy
cargo build --release --bin shimmy
```

编译后，二进制文件位于 `target/release/shimmy`（Linux/macOS）或 `target\release\shimmy.exe`（Windows）。

---

## 添加到 PATH

**Linux / macOS：**
```bash
sudo cp ./shimmy /usr/local/bin/shimmy
```

或仅为当前用户：
```bash
mkdir -p ~/.local/bin
cp ./shimmy ~/.local/bin/shimmy
# 确保 ~/.local/bin 在 PATH 中：
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

**Windows（PowerShell）：**
```powershell
# 复制到用户 bin 目录（自行创建）
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\bin"
Copy-Item .\shimmy.exe "$env:USERPROFILE\bin\shimmy.exe"
# 将该目录添加到 PATH（需重启终端）
[Environment]::SetEnvironmentVariable("PATH", $env:PATH + ";$env:USERPROFILE\bin", "User")
```

---

## 验证安装

```bash
./shimmy --version
```

应输出类似 `shimmy 2.x.x` 的版本信息。

```bash
./shimmy gpu-info
```

应输出检测到的 GPU 信息。如果显示 `No GPU found`，请参阅[故障排查](Troubleshooting)页面。

---

## Shimmy 不包含模型权重

Shimmy 本身不包含任何 LLM 模型权重。你需要单独提供 GGUF 格式的模型文件。

推荐从 [Hugging Face](https://huggingface.co) 下载，搜索模型名称并筛选 GGUF 格式即可。

下载完成后，通过 `SHIMMY_BASE_GGUF` 环境变量指定模型路径：

```bash
export SHIMMY_BASE_GGUF=/path/to/model.gguf
./shimmy serve
```

---

## 常见构建问题

### `error: linker 'cc' not found`（Linux）

```bash
sudo apt install build-essential   # Ubuntu/Debian
sudo dnf install gcc               # Fedora
```

### `error[E0554]: #![feature] may not be used on the stable release channel`

Shimmy 需要 Rust 1.70+。更新 Rust：

```bash
rustup update stable
```

### Windows：MSVC 链接器缺失

安装 [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)，选择"使用 C++ 的桌面开发"工作负载。

### macOS：`xcrun: error: invalid active developer path`

```bash
xcode-select --install
```
