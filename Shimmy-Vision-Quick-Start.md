> **Historical wiki page — not the Shimmy 2.6.7 support contract.** The current releases are [Shimmy 2.6.7](https://github.com/Michael-A-Kuykendall/shimmy/releases/tag/v2.6.7) and [Airframe 0.4.6](https://github.com/Michael-A-Kuykendall/airframe/releases/tag/v0.4.6). Old `moe`, `llama-cuda`, MLX, Vision, unversioned-download, broad GPU/model, and other legacy instructions below are preserved for historical context only. Use the [current quickstart](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/docs/quickstart.md), [supported-model scope](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/docs/SUPPORTED_MODELS.md), [installation guide](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/docs/BINARY_INSTALL.md), and [Wiki Home](Home) instead.

# Shimmy Vision Quick Start

Get up and running with Shimmy Vision in under 5 minutes.

## Prerequisites

- Shimmy installed with vision feature
- A valid Shimmy Vision license key
- Chrome/Chromium (for screenshot features)

## Step 1: Install Shimmy with Vision

```bash
# Basic installation
cargo install shimmy --features llama,vision

# With NVIDIA GPU support (recommended)
cargo install shimmy --features llama,vision,llama-cuda
```

## Step 2: Start the Server

```bash
shimmy serve --bind 127.0.0.1:11435
```

You should see:
```
🚀 Shimmy Vision server running at http://127.0.0.1:11435
```

## Step 3: Test with a Simple Request

### Using curl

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

### Using Python

```python
import requests

response = requests.post(
    "http://127.0.0.1:11435/api/vision",
    json={
        "license": "YOUR-LICENSE-KEY",
        "url": "https://example.com",
        "mode": "brief",
        "screenshot": True
    }
)

result = response.json()
print(result["text_blocks"])
```

### Using JavaScript/Node.js

```javascript
const response = await fetch("http://127.0.0.1:11435/api/vision", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    license: "YOUR-LICENSE-KEY",
    url: "https://example.com",
    mode: "brief",
    screenshot: true
  })
});

const result = await response.json();
console.log(result.text_blocks);
```

## Step 4: Analyze a Local Image

```bash
# Base64 encode your image
IMAGE_B64=$(base64 -w0 myimage.png)

# Send to Vision API
curl -X POST http://127.0.0.1:11435/api/vision \
  -H "Content-Type: application/json" \
  -d "{
    \"license\": \"YOUR-LICENSE-KEY\",
    \"image_base64\": \"$IMAGE_B64\",
    \"mode\": \"ocr\"
  }"
```

## Step 5: Batch Processing

Process multiple images with real-time progress:

```bash
curl -X POST http://127.0.0.1:11435/api/vision/batch \
  -H "Content-Type: application/json" \
  -d '{
    "license": "YOUR-LICENSE-KEY",
    "items": [
      {"id": "page1", "url": "https://example.com", "mode": "brief", "screenshot": true},
      {"id": "page2", "url": "https://github.com", "mode": "web", "screenshot": true}
    ],
    "concurrency": 2
  }'
```

## Common Use Cases

### Web Scraping with Vision

```python
import requests

# Analyze a product page
result = requests.post("http://127.0.0.1:11435/api/vision", json={
    "license": "YOUR-KEY",
    "url": "https://amazon.com/dp/PRODUCT_ID",
    "mode": "web",
    "screenshot": True
}).json()

# Extract price, title, etc. from visual analysis
print(result["dom_map"])
```

### Document OCR

```python
import base64
import requests

# Read and encode document
with open("document.pdf", "rb") as f:
    image_b64 = base64.b64encode(f.read()).decode()

result = requests.post("http://127.0.0.1:11435/api/vision", json={
    "license": "YOUR-KEY",
    "image_base64": image_b64,
    "mode": "ocr"
}).json()

# Get extracted text
text = "\n".join([block["text"] for block in result["text_blocks"]])
print(text)
```

### Screenshot Automation

```python
import requests

urls = [
    "https://competitor1.com",
    "https://competitor2.com",
    "https://competitor3.com"
]

# Batch analyze competitor sites
result = requests.post("http://127.0.0.1:11435/api/vision/batch", json={
    "license": "YOUR-KEY",
    "items": [{"id": url, "url": url, "mode": "full", "screenshot": True} for url in urls],
    "concurrency": 3
})

# Process SSE stream
for line in result.iter_lines():
    if line.startswith(b"data: "):
        event = json.loads(line[6:])
        if event["event"] == "item_complete":
            print(f"Analyzed: {event['data']['id']}")
```

## Next Steps

- [API Reference](Shimmy-Vision-API) - Complete API documentation
- [Analysis Modes](Shimmy-Vision-Modes) - Detailed mode descriptions
- [Troubleshooting](Shimmy-Vision-Troubleshooting) - Common issues and solutions

---

## Need Help?

- **Documentation**: [Shimmy Wiki](https://github.com/Michael-A-Kuykendall/shimmy/wiki)
- **Issues**: [GitHub Issues](https://github.com/Michael-A-Kuykendall/shimmy/issues)
- **Support**: [Contact Us](https://targetedwebresults.com/#contact)
