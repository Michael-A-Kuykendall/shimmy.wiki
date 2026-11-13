> **Historical wiki page — not the Shimmy 2.6.7 support contract.** The current releases are [Shimmy 2.6.7](https://github.com/Michael-A-Kuykendall/shimmy/releases/tag/v2.6.7) and [Airframe 0.4.6](https://github.com/Michael-A-Kuykendall/airframe/releases/tag/v0.4.6). Old `moe`, `llama-cuda`, MLX, Vision, unversioned-download, broad GPU/model, and other legacy instructions below are preserved for historical context only. Use the [current quickstart](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/docs/quickstart.md), [supported-model scope](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/docs/SUPPORTED_MODELS.md), [installation guide](https://github.com/Michael-A-Kuykendall/shimmy/blob/main/docs/BINARY_INSTALL.md), and [Wiki Home](Home) instead.

# Shimmy Vision Analysis Modes

Shimmy Vision offers five analysis modes optimized for different use cases. Each mode balances detail level, processing speed, and token usage.

## Mode Overview

| Mode | Best For | Speed | Detail | Tokens |
|------|----------|-------|--------|--------|
| `ocr` | Text extraction | ⚡⚡⚡ Fast | Text only | Low |
| `layout` | Document structure | ⚡⚡ Medium | Structure + text | Medium |
| `brief` | Quick summaries | ⚡⚡⚡ Fast | Key elements | Low |
| `web` | Web pages | ⚡⚡ Medium | DOM + visual | Medium |
| `full` | Complete analysis | ⚡ Slower | Everything | High |

---

## `ocr` - Optical Character Recognition

**Best for**: Documents, receipts, screenshots with text

Extracts all visible text from an image with position information.

### Response Focus
- Text blocks with bounding boxes
- Reading order detection
- Confidence scores

### Example Use Cases
- PDF text extraction
- Receipt/invoice parsing
- Screenshot text capture
- Handwriting recognition

### Request
```json
{
  "license": "YOUR-KEY",
  "image_base64": "...",
  "mode": "ocr"
}
```

### Response
```json
{
  "mode": "ocr",
  "text_blocks": [
    {
      "text": "Invoice #12345",
      "confidence": 0.98,
      "bbox": {"x": 100, "y": 50, "width": 200, "height": 30}
    },
    {
      "text": "Total: $127.50",
      "confidence": 0.95,
      "bbox": {"x": 100, "y": 400, "width": 150, "height": 25}
    }
  ],
  "processing_ms": 450
}
```

---

## `layout` - Document Layout Analysis

**Best for**: Multi-column documents, forms, newspapers

Analyzes document structure including headers, paragraphs, tables, and reading flow.

### Response Focus
- Section hierarchy
- Reading order
- Table detection
- Form field locations

### Example Use Cases
- Resume parsing
- Form digitization
- Academic paper analysis
- Newspaper article extraction

### Request
```json
{
  "license": "YOUR-KEY",
  "image_base64": "...",
  "mode": "layout"
}
```

### Response
```json
{
  "mode": "layout",
  "layout": {
    "sections": [
      {
        "type": "header",
        "level": 1,
        "text": "Annual Report 2024",
        "bbox": {"x": 0, "y": 0, "width": 800, "height": 60}
      },
      {
        "type": "paragraph",
        "text": "Executive summary content...",
        "bbox": {"x": 50, "y": 100, "width": 350, "height": 200}
      },
      {
        "type": "table",
        "rows": 5,
        "columns": 3,
        "bbox": {"x": 50, "y": 350, "width": 700, "height": 300}
      }
    ],
    "reading_order": [0, 1, 2]
  },
  "text_blocks": [...],
  "processing_ms": 890
}
```

---

## `brief` - Quick Summary

**Best for**: Fast triage, content categorization, thumbnail analysis

Provides a high-level summary without detailed extraction.

### Response Focus
- Content type classification
- Key visual elements
- Brief description
- Primary colors/themes

### Example Use Cases
- Image categorization
- Content moderation triage
- Quick content preview
- Batch processing at scale

### Request
```json
{
  "license": "YOUR-KEY",
  "url": "https://example.com",
  "mode": "brief",
  "screenshot": true
}
```

### Response
```json
{
  "mode": "brief",
  "summary": "Corporate website homepage with navigation menu, hero banner featuring product image, and three feature columns.",
  "content_type": "webpage",
  "key_elements": [
    "navigation_menu",
    "hero_banner",
    "call_to_action_button",
    "footer"
  ],
  "processing_ms": 320
}
```

---

## `web` - Web Page Analysis

**Best for**: Web scraping, competitor analysis, automated testing

Specialized analysis for web pages including DOM structure understanding.

### Response Focus
- Interactive elements (buttons, links, forms)
- DOM hierarchy mapping
- Clickable element coordinates
- Text content extraction

### Example Use Cases
- Web scraping automation
- Competitive analysis
- Accessibility audits
- E2E test automation

### Request
```json
{
  "license": "YOUR-KEY",
  "url": "https://example.com",
  "mode": "web",
  "screenshot": true,
  "viewport_width": 1920,
  "viewport_height": 1080
}
```

### Response
```json
{
  "mode": "web",
  "dom_map": [
    {
      "type": "button",
      "text": "Sign Up",
      "bbox": {"x": 850, "y": 400, "width": 120, "height": 45},
      "clickable": true
    },
    {
      "type": "link",
      "text": "Learn More",
      "href": "/features",
      "bbox": {"x": 100, "y": 500, "width": 100, "height": 20}
    },
    {
      "type": "input",
      "placeholder": "Enter email",
      "bbox": {"x": 700, "y": 400, "width": 140, "height": 45}
    }
  ],
  "text_blocks": [...],
  "links": [
    {"text": "Home", "href": "/"},
    {"text": "Features", "href": "/features"},
    {"text": "Pricing", "href": "/pricing"}
  ],
  "processing_ms": 750
}
```

---

## `full` - Complete Analysis

**Best for**: Deep analysis, comprehensive documentation, when you need everything

Combines all analysis modes into a single comprehensive response.

### Response Focus
- Complete text extraction (OCR)
- Full layout analysis
- Web element mapping
- Content summary
- All metadata

### Example Use Cases
- Archival digitization
- Complete page documentation
- When unsure what data you need
- One-time deep analysis

### Request
```json
{
  "license": "YOUR-KEY",
  "url": "https://example.com",
  "mode": "full",
  "screenshot": true
}
```

### Response
```json
{
  "mode": "full",
  "summary": "E-commerce product page showing...",
  "content_type": "product_page",
  "layout": {
    "sections": [...]
  },
  "dom_map": [...],
  "text_blocks": [...],
  "links": [...],
  "key_elements": [...],
  "metadata": {
    "page_title": "Product Name - Store",
    "viewport": {"width": 1920, "height": 1080}
  },
  "processing_ms": 1250
}
```

---

## Choosing the Right Mode

```
Need just text?
  └─> Use 'ocr'

Need document structure?
  └─> Use 'layout'

Need quick categorization?
  └─> Use 'brief'

Analyzing a web page?
  └─> Use 'web'

Need everything?
  └─> Use 'full'
```

### Performance Tips

1. **Start with `brief`** for batch processing, then use detailed modes only where needed
2. **Use `web` for scraping** - it's optimized for interactive elements
3. **Use `ocr` for documents** - fastest for pure text extraction
4. **Avoid `full` in loops** - the extra data may not be needed

---

## See Also

- [API Reference](Shimmy-Vision-API) - Complete endpoint documentation
- [Quick Start](Shimmy-Vision-Quick-Start) - Get running in 5 minutes
- [Main Vision Page](Shimmy-Vision) - Overview and features
