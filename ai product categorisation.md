### AI Product Categorisation

Transform messy catalogs into clean, consistent taxonomy—automatically.

- **Who it’s for**: Marketplaces, DTC brands, retailers, PIM/DAM teams
- **What it does**: Assigns L1/L2/L3 categories to product images with AI
- **Why it matters**: Faster onboarding, higher search conversion, consistent analytics

## What you get
- **Automatic categorisation**: AI assigns L1/L2/L3 from images
- **Client or Shoppi taxonomy**: Use your own or our curated fashion taxonomy
- **Batch & realtime**: Classify one image or millions
- **Flexible inputs**: File upload, image URL, or product ID
- **API-first**: Simple, scalable, and secure

## Key benefits
- **Cut manual effort**: 90%+ reduction in human tagging
- **Improve discovery**: Cleaner categories → better search, filters, and recommendations
- **Standardise data**: Consistency across vendors, regions, and channels
- **Accelerate onboarding**: Go-live faster with bulk processing

## Features
- **Hierarchy-aware AI**: Predicts L1 → L2 → L3 with parent-child constraints
- **Dual-taxonomy support**: Return both your taxonomy and Shoppi’s (optional)
- **Confidence metrics**: Score, margin, probability, overall confidence (optional)
- **Parallel processing**: Classifies large batches in seconds
- **Secure & private**: Your data stays your data

## How it works
1. **Send images** via URL, upload, or product IDs
2. **AI understands** the product and maps to your category tree
3. **Receive predictions** with optional confidence scores

## API at a glance
- Endpoint: `POST /products/classify/category`
- Inputs: `product_ids`, `image_urls`, `files`
- Options: `shoppi_taxonomy=true|false` (default true), `include_scores=true|false` (default false)

Example:
```bash
curl -X POST "https://api.shoppi.ai/api/v1/clients/{client_id}/products/classify/category?product_ids=123,456&shoppi_taxonomy=true"
```

Sample response:
```json
{
  "results": [
    {
      "product_id": "123",
      "prediction": {
        "shoppi_taxonomy": ["shoes", "sneakers", "running shoes"],
        "client_taxonomy": ["footwear", "sneakers"]
      }
    }
  ]
}
```

## Use cases
- **Marketplaces**: Vendor-normalization and catalog QA
- **Retail**: Clean categories for search, filters, and ads
- **PIM/DAM**: Automate enrichment, reduce backlog

## Pricing
- **Usage-based** with volume discounts
- Free pilot on a sample of your catalog

## FAQs
- **Does it work with our taxonomy?** Yes—your taxonomy is supported out of the box.
- **Do we need to train it?** No—works zero-setup. Fine-tuning optional.
- **How accurate is it?** Typically 85–95% on well-defined categories. We’ll benchmark on your data.
- **What about data security?** Data encrypted in transit and at rest; no model retraining on your data without consent.

## Call to action
- **See it on your data**: Book a 30-minute demo
- **Get started**: Request your API key
