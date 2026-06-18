[Fast Shopify Catalog Scraper](https://apify.com/elegant_economy/fast-shopify-catalog-scraper?fpr=data)

The fastest **Shopify catalog extractor** on the market. Extract complete product catalogs, variant pricing, inventory data, and competitor insights from any Shopify store — with zero browser overhead.

## How to scrape all products from a Shopify store?

Traditional **e-commerce scrapers** use slow headless browsers that render HTML pages, trigger Cloudflare challenges, and miss critical variant data buried in JavaScript. This actor takes a fundamentally different approach.

Instead of parsing HTML, this actor bypasses traditional scraping entirely by hitting Shopify's **raw JSON product endpoints** (`/products.json`). This means:

- ⚡ **Zero Cloudflare blocks** — JSON endpoints are not protected by bot detection
- 📦 **No missed variants** — every size, color, and SKU is captured directly from structured data
- 🚀 **Blazing fast speeds** — no DOM rendering, no JavaScript execution, pure HTTP requests

Simply provide one or more Shopify store URLs and the scraper automatically paginates through the entire catalog.

## Shopify Competitor Price Monitoring

This actor is the perfect **dropshipping product research** and **inventory tracker** tool. Monitor competitor pricing, discover new products, and track inventory changes across multiple stores simultaneously.

### Key Features

- **Multi-Store Support**: Pass an array of Shopify domains and scrape them all in a single run
- **Full Pagination**: Automatically traverses every page of `/products.json` until the entire catalog is extracted
- **Complete Variant Data**: Every variant (size, color, SKU, price, compare-at price, availability) is captured via the **variant pricing API**
- **Resilient Error Handling**: If a domain is not a Shopify store or blocks the endpoint, the actor logs a warning and moves to the next URL — no crashes
- **Pay-Per-Event Billing**: Only $0.001 per product extracted

### Use Cases

- **Competitor app analysis** & price benchmarking
- **Dropshipping product research** — discover trending products across stores
- **Inventory monitoring** — track stock availability changes over time
- **Catalog migration** — export a complete Shopify catalog as structured JSON
- **Mobile app rankings** data enrichment with product metadata

## Input Configuration

| Field | Type | Description |
| --- | --- | --- |
| `store_urls` | String Array | Array of Shopify store root URLs (e.g. `["https://gymshark.com"]`) |

## Output Format

```
{
  "source_domain": "https://gymshark.com",
  "id": 1234567890,
  "title": "Training T-Shirt",
  "handle": "training-t-shirt",
  "vendor": "Gymshark",
  "product_type": "T-Shirts",
  "tags": ["fitness", "training"],
  "variants": [
    {
      "id": 111,
      "title": "S / Black",
      "price": "35.00",
      "compare_at_price": "45.00",
      "sku": "GS-TT-S-BK",
      "available": true
    }
  ],
  "image_url": "https://cdn.shopify.com/s/files/...",
  "created_at": "2024-06-01T10:00:00-05:00",
  "updated_at": "2025-01-15T12:00:00-05:00"
}
```

*Built on the Apify platform. The ultimate ASO tool for e-commerce intelligence.*