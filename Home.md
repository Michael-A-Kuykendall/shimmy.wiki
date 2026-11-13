# Shimmy Wiki — Current Release

> **Current releases (November 12, 2026):** [Shimmy 2.6.7](https://github.com/Michael-A-Kuykendall/shimmy/releases/tag/v2.6.7) and [Airframe 0.4.6](https://github.com/Michael-A-Kuykendall/airframe/releases/tag/v0.4.6). This wiki contains older pages originally written for previous architectures. Use the maintained repository documentation below for current behavior; do not use the old MoE, llama.cpp, MLX, Vision, or unversioned binary-install instructions as support claims.

Shimmy is an Apache-2.0 local GGUF inference server/CLI powered by the Airframe Rust/WGSL GPU engine. It exposes a **selected** OpenAI-compatible API; it is **not** a complete drop-in replacement for every OpenAI SDK or endpoint.

## Install the released version

With a Rust toolchain and the appropriate platform dependencies:

```sh
cargo install shimmy --version 2.6.7 --locked
shimmy --version
```

For verified native Linux x86-64/ARM64, Windows x86-64, or macOS ARM64 downloads and checksums, use the [native installation guide](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/docs/BINARY_INSTALL.md). For the versioned Linux AMD64/ARM64 container, use `ghcr.io/michael-a-kuykendall/shimmy:2.6.7` and follow the [Docker guide](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/README-DOCKER.md). The `latest` GHCR tag was **not** changed to 2.6.7. Custom [Homebrew and Scoop instructions](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/docs/BINARY_INSTALL.md) are available; no npm release was made.

## Maintained documentation

- [Quickstart and verified model setup](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/docs/quickstart.md)
- [Supported models, exact fixtures and unsupported configurations](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/docs/SUPPORTED_MODELS.md)
- [Numerical and platform certification](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/docs/CERTIFICATION.md)
- [API routes and response semantics](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/docs/API.md)
- [Authentication and browser-origin configuration](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/docs/CONFIGURATION.md)
- [Deployment and versioned GHCR](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/README-DOCKER.md)
- [Current release notes](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/CHANGELOG.md)
- [Security policy](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/SECURITY.md)
- [Licensing and the libfse 0.1.4 additional Apache-2.0 grant](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/LICENSING.md)
- [简体中文](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/docs/zh-CN/README.md) · [繁體中文](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/docs/zh-TW/README.md)

## Certified scope and limitations

The **released Shimmy 2.6.7 / Airframe 0.4.6** includes the Apple M1 (Virtual) / Apple Paravirtual Metal corrections, with **198/198 full-logit numerical comparisons** passing the frozen reference gates. This is **not** physical M4 certification: **physical M4 remains NOT_RUN**. Qwen3.5 execution, DGX Spark GPU inference, INT4 KV, experimental kernels, MoE, hybrid-recurrent and multimodal execution are **not** certified or are unsupported by this release. WSL GPU stability remains under investigation. Native installation/CLI success does not certify every platform's GPU inference.

## Earlier wiki pages

The older **GPU Support**, **Installation Guide**, and **Shimmy Vision** wiki pages reflect historical implementations or proposals. Their older `--features moe`, `--features llama-cuda,moe`, MLX, generic model-family and Vision instructions should **not** be used for 2.6.7. Follow the maintained documentation links above instead.

[GitHub issues](https://github.com/Michael-A-Kuykendall/shimmy/issues) · [Project repository](https://github.com/Michael-A-Kuykendall/shimmy)
