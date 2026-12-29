# E-commerce reference

Subcommands: `amazon-search`, `amazon-product`, `amazon-seller`, `amazon-seller-products`, `shopify-products`, `shopify-collections`. 5 credits each.

---

## amazon-search

```bash
hasdata amazon-search --q "wireless earbuds" [--domain www.amazon.com] --raw | jq '.productResults[]'
```

- `--q TEXT` (required)
- `--domain www.amazon.com|www.amazon.co.uk|www.amazon.de|www.amazon.in|www.amazon.co.jp|www.amazon.fr|www.amazon.it|www.amazon.es|www.amazon.com.br|www.amazon.com.mx|www.amazon.ca|www.amazon.com.au`
- `--page N` — pagination
- `--sort-by featured|priceLowToHigh|priceHighToLow|avgCustomerReview|newestArrivals|bestSellers`

Per-result fields: `asin`, `title`, `price`, `url`, `image`, `reviews`, `badges`, `deliveryInfo`.

## amazon-product

```bash
hasdata amazon-product --asin B0D1XD1ZV3 --domain www.amazon.com --raw | jq .product
```

- `--asin ASIN` (required)
- `--domain` as above
- `--other-sellers` — include competing seller offers

Returns top-level `requestMetadata` + `product` (`asin`, `url`, `title`, `isAvailable`, `price`, `featureBullets`, `variants`, `images`, `specification`, `reviewsInfo`, `seller`).

## amazon-seller

```bash
hasdata amazon-seller --seller-id A1234567890ABC [--domain www.amazon.com] --raw
```

Seller profile: name, ratings, review count, returns policy, shipping policy, "About" content.

## amazon-seller-products

```bash
hasdata amazon-seller-products --seller-id A1234567890ABC [--domain www.amazon.com] [--page 1] --raw
```

List of products from a specific seller — useful for competitor analysis or storefront crawling.

---

## shopify-products

```bash
hasdata shopify-products --url "https://store.example.com" [--page 1] --raw | jq '.products[]'
```

Works on any Shopify store (it queries the public `/products.json`-style endpoint). Returns title, vendor, product_type, variants[] (with prices, SKUs, stock), images, tags, handle.

## shopify-collections

```bash
hasdata shopify-collections --url "https://store.example.com" --raw | jq '.collections[]'
```

For drilling into a specific collection, append `/collections/SLUG` to the URL or use the collection handle returned here.

---

## Non-obvious use cases

- **Cross-marketplace price arbitrage** — same `--asin` across `--domain www.amazon.com|www.amazon.co.uk|www.amazon.de`; compare `currentPrice` and `symbol` after converting to a common currency. Useful for grey-market resellers and buyers shipping internationally.
- **"Is this product still available?"** — `amazon-product --asin X --raw | jq '.product.isAvailable'`. Avoids hallucinating an answer based on stale training data.
- **Variant matrix dump** — `amazon-product --asin X --raw | jq '.product.variants[]?'` returns the variant matrix with ASINs and options when present.
- **Counterfeit-listing detection** — `amazon-search --q "BRAND PRODUCT" --raw` to collect `.productResults[].asin`, then `amazon-product --asin X --raw | jq '.product | {seller, sellerUrl}'` (`sellerUrl` is optional) to spot non-authorized sellers and pivot to `amazon-seller`.
- **Storefront catalog** — `amazon-seller-products --seller-id X --page 1..N` paginates a seller's full catalog; useful for competitor analysis or due diligence on a vendor.
- **"What were the bestsellers in category X?"** — `amazon-search --q "CATEGORY KEYWORD" --sort-by bestSellers` returns Amazon's bestseller ranking (`--sort-by avgCustomerReview` for review-weighted).
- **Lead enrichment for a Shopify store** — `shopify-products --url store.example.com --raw` exposes vendor names, tags, product types, SKUs — useful for competitor product-line audits.
- **Stock check** — `shopify-products` returns each variant's `available` boolean; can power "notify me when X is back" without scraping the cart UI.
- **Price-drop monitoring** — schedule `amazon-product --asin X` daily; persist `.product.price.currentPrice` to a file; alert when delta > N%.
- **A/B-test detection** — same `--asin` from two different `--proxy-country` settings (via web-scraping fallback if amazon-product doesn't support it) sometimes shows different price/title due to A/B tests.
- **Gift-card / coupon discovery** — `google-shopping --q "PRODUCT"` often surfaces resellers offering rebates Amazon doesn't show.
- **Product-image extraction for a moodboard** — `amazon-product --asin X --raw | jq -r '.product.images[]'` returns CDN URLs you can download separately.
- **Compare reviews summary** — `amazon-product --asin X --raw | jq '.product.reviewsInfo'` gives rating, total review count and summary aspects without scraping the review page.
- **Build a Shopify product feed for ads** — `shopify-products --url X --raw | jq -c '.products[] | {id, title, price: .variants[0].price, url: ("https://" + $store + "/products/" + .handle)}'`.

## Common patterns

```bash
# Price tracking — pull current price for a known ASIN
hasdata amazon-product --asin "$ASIN" --raw | jq '.product.price'

# Product discovery → details fan-out
hasdata amazon-search --q "$Q" --raw \
  | jq -r '.productResults[].asin' \
  | head -5 \
  | xargs -I{} hasdata amazon-product --asin {} --raw

# Compare across marketplaces
for d in www.amazon.com www.amazon.co.uk www.amazon.de; do
  echo "=== $d ==="
  hasdata amazon-product --asin "$ASIN" --domain "$d" --raw \
    | jq '.product.price | {symbol, currentPrice}'
done
```

