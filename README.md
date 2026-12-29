# gaming-pc-builder

Static GitHub Pages builder for I.T Repair All.

## Shop stock file

The builder fetches `pc-parts-stock.json` from the site root at runtime (`cache: "no-store"`). If that file is missing or invalid, the builder keeps working with its normal parts database.

The daily automation should overwrite **only** `pc-parts-stock.json` at the repository root. Do not hard-code products in `index.html`.

Schema:

```json
{
  "updated": "ISO-8601 timestamp",
  "source": "https://www.itrepairall.co.uk/shop-2",
  "products": [
    {
      "sku": "PLESS-123",
      "name": "Product name",
      "price": 57.60,
      "currency": "GBP",
      "url": "https://www.itrepairall.co.uk/product-page/<slug>",
      "image": "https://static.wixstatic.com/media/...",
      "partType": "Graphics cards",
      "slot": "gpu",
      "brand": "ASUS",
      "condition": "New",
      "inStock": true
    }
  ]
}
```

`slot` must be one of: `cpu`, `cooler`, `motherboard`, `ram`, `storage`, `gpu`, `psu`, `case`, `monitor`, `peripherals`, `networking`, or `other`.

Only products with `inStock` not set to `false` are shown. Core slots list matching shop parts first. `networking`, `other`, and peripherals that are not a keyboard, mouse or headset appear in **Add-ons we stock**. That add-on list is paged, and shop images lazy-load. A missing image shows a placeholder.

Every hardware part also has **Compare prices online** search links (Amazon UK, Scan, Overclockers UK, CCL, Currys, eBay UK, Box and PriceSpy). Those URLs are built in one helper in `index.html`, so affiliate tags can be added later in `AFFILIATE`. The builder does not show live retailer prices.

## Catalogue photos

Catalogue parts use a local photo only when the source title or product page matches that model. Photos are `img/parts/<id>.webp`, the runtime lookup is `img/parts/index.json`, and each source URL is recorded in `img/parts/sources.json`. A part with no trustworthy photo keeps the icon fallback. Shop stock parts still use the image URL from `pc-parts-stock.json`.
