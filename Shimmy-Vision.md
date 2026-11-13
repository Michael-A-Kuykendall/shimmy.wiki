> **Historical wiki page — not the Shimmy 2.6.7 support contract.** The current releases are [Shimmy 2.6.7](https://github.com/Michael-A-Kuykendall/shimmy/releases/tag/v2.6.7) and [Airframe 0.4.6](https://github.com/Michael-A-Kuykendall/airframe/releases/tag/v0.4.6). Old `moe`, `llama-cuda`, MLX, Vision, unversioned-download, broad GPU/model, and other legacy instructions below are preserved for historical context only. Use the [current quickstart](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/docs/quickstart.md), [supported-model scope](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/docs/SUPPORTED_MODELS.md), [installation guide](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/docs/BINARY_INSTALL.md), and [Wiki Home](Home) instead.

# Shimmy Vision

**Shimmy Vision** is a commercial add-on for Shimmy that provides local AI-powered vision capabilities. Run image analysis, OCR, web scraping with visual understanding, and more - all locally on your hardware with complete privacy.

## 🎯 Key Features

- **100% Local Processing** - Your images never leave your machine
- **OpenAI Vision API Compatible** - Drop-in replacement for existing code
- **Multiple Analysis Modes** - OCR, layout, brief, web, full analysis
- **Batch Processing** - Process multiple images with SSE streaming
- **Screenshot Automation** - Capture and analyze web pages automatically

## 📦 Installation

Shimmy Vision requires the base Shimmy installation plus the `vision` feature:

```bash
# Install with vision support
cargo install shimmy --features llama,vision

# With CUDA GPU acceleration
cargo install shimmy --features llama,vision,llama-cuda
```

## 🚀 Quick Start

### 1. Start the Server

```bash
shimmy serve --bind 127.0.0.1:11435
```

### 2. Make a Vision Request

```bash
curl -X POST http://127.0.0.1:11435/api/vision \
  -H "Content-Type: application/json" \
  -d '{
    "license": "YOUR-LICENSE-KEY",
    "url": "https://example.com",
    "mode": "brief",
    "screenshot": true
  }'
```

## 📋 API Reference

### Single Vision Request

**Endpoint:** `POST /api/vision`

```json
{
  "license": "YOUR-LICENSE-KEY",
  "url": "https://example.com",
  "image_base64": "base64-encoded-image",
  "mode": "ocr|layout|brief|web|full",
  "screenshot": true,
  "viewport_width": 1920,
  "viewport_height": 1080
}
```

| Parameter | Required | Description |
|-----------|----------|-------------|
| `license` | Yes | Your Shimmy Vision license key |
| `url` | One of url/image_base64 | URL to screenshot and analyze |
| `image_base64` | One of url/image_base64 | Base64-encoded image data |
| `mode` | No | Analysis mode (default: `brief`) |
| `screenshot` | No | Take screenshot of URL (default: `false`) |
| `viewport_width` | No | Browser viewport width (default: `1920`) |
| `viewport_height` | No | Browser viewport height (default: `1080`) |

### Batch Vision Request

**Endpoint:** `POST /api/vision/batch`

Process multiple images with real-time progress via Server-Sent Events (SSE).

```json
{
  "license": "YOUR-LICENSE-KEY",
  "items": [
    {
      "id": "item-1",
      "url": "https://example.com",
      "mode": "brief",
      "screenshot": true
    },
    {
      "id": "item-2",
      "image_base64": "...",
      "mode": "ocr"
    }
  ],
  "concurrency": 2
}
```

**SSE Events:**
- `batch_start` - Batch processing started
- `item_start` - Individual item started
- `item_complete` - Individual item completed
- `item_error` - Individual item failed
- `batch_complete` - All items processed

## 🎨 Analysis Modes

| Mode | Description | Best For |
|------|-------------|----------|
| `ocr` | Extract text only | Documents, receipts |
| `layout` | Text + structural layout | Forms, tables |
| `brief` | Quick summary | Web pages, screenshots |
| `web` | Web-optimized analysis | Web scraping |
| `full` | Complete analysis | Detailed inspection |

## 🔑 Licensing

Shimmy Vision requires a valid license key. Purchase options:

| Tier | Price | Requests/Month |
|------|-------|----------------|
| Developer | $12/mo | 2,500 |
| Professional | $29/mo | 10,000 |
| Startup | $49/mo | 50,000 |
| Enterprise | $299/mo | Unlimited |
| Lifetime | $499 one-time | Unlimited forever |

**[Purchase a License →](https://shimmy-vision.targetedwebresults.com)**

### License Validation

Your license is validated against Keygen.sh on each request. The license must have the `VISION_ANALYSIS` entitlement.

**HTTP Error Codes:**
- `402` - No license provided
- `403` - Invalid, expired, suspended, or missing entitlement

## 🔒 Privacy & Security

- **Local Processing**: All image analysis runs on your hardware
- **No Data Transmission**: Images are never sent to external servers
- **License Validation Only**: Only your license key is verified online
- **Offline Grace Period**: 24-hour cached validation for network outages

## 💻 Supported Models

Shimmy Vision supports vision-capable GGUF models:

- **MiniCPM-V** (recommended) - Fast and accurate
- **LLaVA** - Good general-purpose vision
- Other vision-capable GGUF models

## 🛠️ Troubleshooting

### Common Issues

**"MISSING_LICENSE" error**
- Ensure you include the `license` field in your request

**"INVALID_LICENSE" error**
- Check your license key is correct
- Verify your license hasn't expired
- Ensure your license has the VISION_ANALYSIS entitlement

**Slow processing**
- Enable GPU acceleration with `--features llama-cuda`
- Reduce image resolution with `SHIMMY_VISION_MAX_LONG_EDGE`

## 📞 Support

- **Documentation**: [Shimmy Wiki](https://github.com/Michael-A-Kuykendall/shimmy/wiki)
- **Issues**: [GitHub Issues](https://github.com/Michael-A-Kuykendall/shimmy/issues)
- **Contact**: [Support](https://targetedwebresults.com/#contact)

---

*Shimmy Vision is a product of [Targeted Web Results LLC](https://targetedwebresults.com)*
