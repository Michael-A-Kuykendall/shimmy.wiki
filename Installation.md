**Languages:** [简体中文](Installation-zh-CN) · [繁體中文](Installation-zh-TW)

# Installation

---

## Requirements

| Requirement | Minimum |
|-------------|---------|
| OS | Windows 10/11, macOS 12+, Linux (GLIBC 2.31+) |
| GPU | DirectX 12 (Windows), Vulkan (Linux), or Metal (macOS) capable GPU |
| VRAM | ~800 MB (for smallest model: TinyLlama Q4_0) |
| RAM | 4 GB+ (8 GB+ recommended) |
| Disk | ~50 MB for Shimmy binary; model files are separate |

> **Note:** Integrated GPUs (Intel/AMD iGPU) can typically run 1B-parameter models, but more slowly than a discrete GPU.

---

## Option 1: Download Pre-built Binary (Recommended)

No Rust toolchain required.

**Linux (x86_64):**
```bash
curl -L https://github.com/shimmy-ai/shimmy/releases/latest/download/shimmy-linux-x86_64.tar.gz | tar xz
```

**Linux (ARM64):**
```bash
curl -L https://github.com/shimmy-ai/shimmy/releases/latest/download/shimmy-linux-aarch64.tar.gz | tar xz
```

**macOS (Apple Silicon):**
```bash
curl -L https://github.com/shimmy-ai/shimmy/releases/latest/download/shimmy-macos-aarch64.tar.gz | tar xz
```

**macOS (Intel):**
```bash
curl -L https://github.com/shimmy-ai/shimmy/releases/latest/download/shimmy-macos-x86_64.tar.gz | tar xz
```

**Windows (PowerShell):**
```powershell
Invoke-WebRequest -Uri "https://github.com/shimmy-ai/shimmy/releases/latest/download/shimmy-windows-x86_64.zip" -OutFile shimmy.zip
Expand-Archive shimmy.zip -DestinationPath .
```

---

## Option 2: Build from Source

Requires **Rust 1.70 or later**. Install Rust via [rustup.rs](https://rustup.rs) if needed.

```bash
git clone https://github.com/shimmy-ai/shimmy.git
cd shimmy
cargo build --release --bin shimmy
```

The binary will be at `target/release/shimmy` (Linux/macOS) or `target\release\shimmy.exe` (Windows).

---

## Add to PATH

**Linux / macOS:**
```bash
sudo cp ./shimmy /usr/local/bin/shimmy
```

Or for the current user only:
```bash
mkdir -p ~/.local/bin
cp ./shimmy ~/.local/bin/shimmy
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\bin"
Copy-Item .\shimmy.exe "$env:USERPROFILE\bin\shimmy.exe"
[Environment]::SetEnvironmentVariable("PATH", $env:PATH + ";$env:USERPROFILE\bin", "User")
```

Restart your terminal after updating PATH on Windows.

---

## Verify Installation

```bash
./shimmy --version
```

Expected output: `shimmy 2.x.x`

```bash
./shimmy gpu-info
```

Should display your GPU name, available VRAM, and the WebGPU backend in use. If it shows `No GPU found`, see [Troubleshooting](Troubleshooting).

---

## Shimmy Does Not Include Model Weights

Shimmy is a server runtime — it does not ship with any LLM weights. You provide a GGUF file and Shimmy runs it.

Download GGUF files from [Hugging Face](https://huggingface.co) by searching for a model name and filtering by GGUF format. Then point Shimmy at the file:

```bash
export SHIMMY_BASE_GGUF=/path/to/model.gguf
./shimmy serve
```

See [Supported Models](Supported-Models) for a list of verified models.

---

## Troubleshooting Build Issues

### `error: linker 'cc' not found` (Linux)

```bash
sudo apt install build-essential   # Ubuntu/Debian
sudo dnf install gcc               # Fedora
```

### `error[E0554]: #![feature] may not be used on the stable release channel`

Shimmy requires Rust 1.70+. Update your toolchain:

```bash
rustup update stable
```

### Windows: MSVC linker not found

Install [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) and select the **Desktop development with C++** workload.

### macOS: `xcrun: error: invalid active developer path`

```bash
xcode-select --install
```

### Linux: `GLIBC_2.xx not found` at runtime

The pre-built binary targets a minimum GLIBC version. If your system is older, build from source — the resulting binary will link against your system's GLIBC.
