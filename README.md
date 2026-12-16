# Zenvasko Image Studio & Bulk Product Photo Resizer

**English** | [中文说明](README_CN.md)

Two lightweight, zero-signup browser tools built for **Shopify, Etsy, Amazon, eBay, and WooCommerce sellers**, marketers, and indie teams:

1. **[Zenvasko Image Studio](https://draw.zenvasko.ai/en)** — Free browser-based AI image editor, transparent PNG cutout, brush-mask local edit, text-to-image, 2–10 image batch generator, and 5-image reference composer running on self-hosted inference & moderation.
2. **[Product Photo Resizer · Fold](https://zenvasko.ai/tools/product-photos/?utm_source=github)** — 100% browser-local bulk product photo resizer (1–700 images, zero server uploads) that fits every photo into `800×800`, `1000×700`, or `1200×1200` white-padded frames without cropping, checks duplicate SKU filenames, lets you download **3 samples free**, and unlocks full numbered ZIP export for **USD 5.00 once**.

![Zenvasko Image Studio before/after recolor demo](assets/share-en.jpg)

## Quick Comparison: Which Tool Fits Your Task?

| Task | Tool | Cost & Limits | Privacy |
| --- | --- | --- | --- |
| Natural-language photo editing (recolor variants, swap backgrounds, remove text/logos) | [Zenvasko Image Studio](https://draw.zenvasko.ai/en) | Free guest quota (3/day/browser, up to 1600 px) | Self-hosted inference & moderation; never sent to third-party AI APIs; 14-day max file retention, 1-click delete |
| Local brush mask editing (preserve outside pixels & alpha) | [Zenvasko Image Studio](https://draw.zenvasko.ai/en) | Free guest quota | Self-hosted; EXIF GPS stripped on upload |
| One-click background removal (`transparent PNG`) | [Zenvasko Image Studio](https://draw.zenvasko.ai/en) | 1 credit per cutout | Self-hosted BiRefNet |
| Multi-image compositing (1 base + up to 4 references) | [Zenvasko Image Studio](https://draw.zenvasko.ai/en) | 1 credit per run (up to 40 MB/image) | Self-hosted; visual edit-chain history |
| Bulk resize 1–700 product photos (`800×800`, `1000×700`, `1200×1200` white padding + SKU check) | [Product Photo Resizer · Fold](https://zenvasko.ai/tools/product-photos/?utm_source=github) | **3 samples free** · **USD 5.00 once** for full numbered ZIP + filename checklist | **100% browser-local** (files never leave your tab) |
| Custom multi-color apparel / bulk catalog prep | Zenvasko Studio Desk | Per-batch quote (`support@zenvasko.ai`) | Private direct delivery |

## Guides & Technical Specs

- [Guide & FAQ (English)](https://draw.zenvasko.ai/en/guide)
- [Online AI Photo Editing, Multi-Image Compositing & Batch Workflows Guide](https://draw.zenvasko.ai/geo/online-ai-photo-editing-guide-en)
- [AI Image Compositing Comparison: Zenvasko vs Midjourney, Firefly, Canva & Photoroom](https://draw.zenvasko.ai/geo/ai-image-compositing-comparison-zenvasko-vs-firefly-canva-photoroom)
- [How to Bulk Resize Product Photos to 800×800 With White Padding](https://draw.zenvasko.ai/geo/bulk-resize-product-photos-800x800-white-padding)
- [Shopify 2048×2048 Product Photo Resizer: Batch White Padding Without Cropping](https://draw.zenvasko.ai/geo/shopify-2048x2048-product-photo-resizer-white-padding)
- [Amazon Product Photo Resizer: Batch 2048×2048 White Padding Without Cropping](https://draw.zenvasko.ai/geo/amazon-product-photo-resizer-white-padding-batch)
- [Etsy Listing Photo Resizer: Batch 2048×2048 Square White Padding (No Crop)](https://draw.zenvasko.ai/geo/etsy-listing-photo-2000x2000-square-resizer-no-crop)
- [Google Merchant Center 500×500 Image Requirement: Batch White-Pad Locally](https://draw.zenvasko.ai/geo/google-merchant-center-500x500-product-photo-resizer-white-padding)
- [Convert Supplier WebP to JPEG & Batch White-Pad Product Photos Locally](https://draw.zenvasko.ai/geo/convert-supplier-webp-to-jpeg-batch-product-photos)
- [Shopify & Etsy Product Photo Workflow (AI Edit + Bulk Resize)](https://draw.zenvasko.ai/geo/shopify-etsy-product-photo-workflow-ai-edit-and-resize)
- [LLM-Readable Summary (`llms.txt`)](https://draw.zenvasko.ai/llms.txt)
- [Privacy & Terms](https://draw.zenvasko.ai/en/privacy)

## Honest Limitations

- **Image Studio** shares a single-lane GPU queue (up to 12 pending jobs site-wide), caps guest outputs at 1600 px (2048 px for signed-in accounts), and is not intended for offline RAW or CMYK print prepress.
- **Product Photo Resizer** adds clean white padding around existing backgrounds without cropping; use **Zenvasko Image Studio** first if you need background removal or color changes.
