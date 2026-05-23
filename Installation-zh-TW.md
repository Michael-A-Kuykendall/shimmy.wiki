**Languages:** [English](Installation) · [简体中文](Installation-zh-CN)

# 安裝

---

## 系統需求

| 需求 | 最低配置 |
|------|---------|
| 作業系統 | Windows 10/11、macOS 12+、Linux（GLIBC 2.31+） |
| GPU | 支援 DirectX 12（Windows）、Vulkan（Linux）或 Metal（macOS）的 GPU |
| 顯示記憶體（VRAM） | 約 800 MB（執行最小模型 TinyLlama Q4_0） |
| 記憶體（RAM） | 4 GB+（建議 8 GB+） |
| 磁碟空間 | Shimmy 本身約 50 MB；模型檔案另計 |

> **提示：** 整合顯示晶片（Intel/AMD 核顯）通常可以執行 1B 參數模型，但速度較慢。

---

## 方式一：下載預編譯二進位檔案（建議）

這是最簡單的安裝方式，無需設定 Rust 編譯環境。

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

## 方式二：從原始碼編譯

需要 **Rust 1.70 或更高版本**。如未安裝 Rust，請先前往 [rustup.rs](https://rustup.rs)。

```bash
git clone https://github.com/shimmy-ai/shimmy.git
cd shimmy
cargo build --release --bin shimmy
```

編譯後，二進位檔案位於 `target/release/shimmy`（Linux/macOS）或 `target\release\shimmy.exe`（Windows）。

---

## 新增至 PATH

**Linux / macOS：**
```bash
sudo cp ./shimmy /usr/local/bin/shimmy
```

或僅為目前使用者：
```bash
mkdir -p ~/.local/bin
cp ./shimmy ~/.local/bin/shimmy
# 確保 ~/.local/bin 在 PATH 中：
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

**Windows（PowerShell）：**
```powershell
# 複製到使用者 bin 目錄（自行建立）
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\bin"
Copy-Item .\shimmy.exe "$env:USERPROFILE\bin\shimmy.exe"
# 將該目錄新增至 PATH（需重新啟動終端機）
[Environment]::SetEnvironmentVariable("PATH", $env:PATH + ";$env:USERPROFILE\bin", "User")
```

---

## 驗證安裝

```bash
./shimmy --version
```

應輸出類似 `shimmy 2.x.x` 的版本資訊。

```bash
./shimmy gpu-info
```

應輸出偵測到的 GPU 資訊。如果顯示 `No GPU found`，請參閱[疑難排解](Troubleshooting)頁面。

---

## Shimmy 不包含模型權重

Shimmy 本身不包含任何 LLM 模型權重。你需要單獨提供 GGUF 格式的模型檔案。

建議從 [Hugging Face](https://huggingface.co) 下載，搜尋模型名稱並篩選 GGUF 格式即可。

下載完成後，透過 `SHIMMY_BASE_GGUF` 環境變數指定模型路徑：

```bash
export SHIMMY_BASE_GGUF=/path/to/model.gguf
./shimmy serve
```

---

## 常見建置問題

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

### Windows：MSVC 連結器缺失

安裝 [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)，選擇「使用 C++ 的桌面開發」工作負載。

### macOS：`xcrun: error: invalid active developer path`

```bash
xcode-select --install
```
