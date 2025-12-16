# Shimmy Wiki

Welcome to the **Shimmy** documentation wiki - your comprehensive guide to the 5MB Ollama alternative.

## 🚀 Quick Navigation

### Getting Started
- [Installation Guide](Installation-Guide) - Install shimmy on all platforms
- [Quick Start](Quick-Start) - Get running in 5 minutes
- [Configuration](Configuration) - Configure shimmy for your needs

### Features
- [GPU Support](GPU-Support) - CUDA, Metal, and MOE hybrid acceleration
- MOE Support - Mixture of Experts CPU/GPU offloading *(documentation coming soon)*
- Model Filtering - Smart LLM-only model discovery *(documentation coming soon)*
- OpenAI API - Full compatibility with existing tools *(documentation coming soon)*

### 🔬 Shimmy Vision (NEW)
- [Shimmy Vision](Shimmy-Vision) - Local AI vision API overview
- [Quick Start](Shimmy-Vision-Quick-Start) - Get Vision running in 5 minutes
- [API Reference](Shimmy-Vision-API) - Complete endpoint documentation
- [Analysis Modes](Shimmy-Vision-Modes) - OCR, Layout, Web, Brief, Full
- [Troubleshooting](Shimmy-Vision-Troubleshooting) - Common issues and solutions

### Development
- [Building from Source](Building-from-Source) - Compile shimmy yourself
- [Contributing](Contributing) - How to contribute to shimmy
- [Architecture](Architecture) - Technical architecture overview
- [Release Process](Release-Process) - How releases are created

### Troubleshooting
- [Common Issues](Common-Issues) - Solutions to common problems
- [Performance Tuning](Performance-Tuning) - Optimize shimmy performance
- [Model Loading Issues](Model-Loading-Issues) - Fix model discovery problems

## 🎯 What is Shimmy?

Shimmy is a **lightweight Ollama alternative** that provides:

- ✅ **OpenAI API compatibility** - drop-in replacement for existing tools
- ✅ **MOE CPU offloading** - run 70B+ models on consumer hardware
- ✅ **Smart model filtering** - automatically excludes non-LLM models
- ✅ **Multi-GPU support** - CUDA, Metal, Vulkan, OpenCL acceleration
- ✅ **Release gate quality** - 6-gate validation ensures reliability
- ✅ **Cross-platform** - Windows, macOS, Linux binaries
- ✅ **Lightweight** - sub-10MB binary vs 500MB+ alternatives
- ✅ **Vision API** - AI-powered OCR, layout analysis, web scraping

## 📦 Quick Install

```bash
# Linux/macOS
curl -L https://github.com/Michael-A-Kuykendall/shimmy/releases/latest/download/shimmy -o shimmy
chmod +x shimmy

# Windows
curl -L https://github.com/Michael-A-Kuykendall/shimmy/releases/latest/download/shimmy.exe -o shimmy.exe

# With Rust/Cargo (recommended - includes MOE)
cargo install shimmy --features moe

# CUDA + MOE for NVIDIA GPUs
cargo install shimmy --features llama-cuda,moe
```

## 🔗 External Links

- [GitHub Repository](https://github.com/Michael-A-Kuykendall/shimmy)
- [Latest Release](https://github.com/Michael-A-Kuykendall/shimmy/releases/latest)
- [Issue Tracker](https://github.com/Michael-A-Kuykendall/shimmy/issues)
- [VS Code Extension](https://marketplace.visualstudio.com/items?itemName=MichaelKuykendall.shimmy-vscode)

---

*📝 This wiki is automatically maintained and updated with each release.*