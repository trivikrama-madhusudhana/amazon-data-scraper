# Amazon Data Scraper

One actor that pulls six kinds of Amazon data across 20-plus marketplaces: search results, full product detail, best sellers, new releases, seller storefronts, and keyword suggestions. Output is clean JSON, CSV, or Excel. No browser involved, so it stays fast and cheap.

[![Run on Apify](https://img.shields.io/badge/Run_on-Apify-00C853?style=for-the-badge&logo=apify&logoColor=white)](https://apify.com/automation_craft/amazon-data-scraper)

It runs on Apify. This repo documents what the scraper covers and the Amazon-specific quirks it has to work around. The actor code itself is private.

## The tricky parts

Amazon isn't one consistent website. It's dozens of page variants served semi-randomly, and the price you came for is often the thing missing from the HTML. Most of the effort went into parsing that never gives up on the first try.

### The disappearing price

Amazon sometimes serves what they call a deferred buybox, a product page where the price simply isn't in the static HTML at all. Which variant you get is close to a coin flip per request. Rather than report a null and move on, the scraper refetches the same product a couple of times on fresh sessions until it lands a variant that actually carries a price, then stops. That one behavior is the difference between a product feed that's 70% priced and one that's near complete.

### Two ways to render the same number

Even when the price is present, Amazon writes it two different ways. Sometimes it's a hidden `.a-offscreen` string like `$248.00`, sometimes it's split across a whole-part and a fraction-part element with the offscreen copy left empty. The parser reads the composed text of the price element so the symbol, whole, and fraction glue back together, and falls back to the page's embedded state JSON when even that is absent.

### Not getting blocked, and not charging you when it happens

Requests go out with a same-site referer and a matching language header, which measurably lowers Amazon's cold-request block rate. When a page does come back as a block or a captcha wall, it produces no row, and no row means no charge. You pay for products that actually parsed, never for Amazon's defenses.

### Six modes, one crawl

Search, product detail, best sellers, new releases, seller storefront, and keyword suggestions all flow through a single request builder and a shared crawl loop. Each mode just seeds different starting URLs and picks a different parser. List modes paginate only while a page keeps producing results, so a thin category doesn't burn requests spinning through empty pages.

There's also the small stuff: spec tables split on colons and invisible bidirectional characters, availability read from a visible span rather than an inline script, best-seller rank pulled best-effort across the handful of layouts Amazon rotates through.

## Modes

| Mode | What you give it | What you get back |
|------|------------------|-------------------|
| Search | Keywords | Ranked product cards |
| Product detail | ASINs or product URLs | Full product record |
| Best sellers | A category | Ranked best-seller list |
| New releases | A category | Ranked new-release list |
| Seller storefront | Seller IDs | That seller's catalogue |
| Keyword suggestions | Seed terms | Amazon's autocomplete ideas |

## Output (product detail)

| Field | Type | Notes |
|-------|------|-------|
| `title` | String | Product title |
| `price` | Number | Current price, once a price-bearing variant is found |
| `currency` | String | Marketplace currency |
| `rating` | Number | Average star rating |
| `reviewsCount` | Number | Total ratings |
| `asin` | String | Amazon product ID |
| `brand` | String | Brand, with a spec-table fallback |
| `availability` | String | In-stock text |
| `features` | Array | Bullet points |
| `specs` | Object | Product information table |
| `images` | Array | Image URLs |
| `bestSellerRank` | Array | Category ranks where present |
| `url` | String | Canonical product URL |

## Input

| Field | Type | Notes |
|-------|------|-------|
| `mode` | String | Which of the six data types to pull |
| `search` | Array | Terms for search and suggestion modes |
| `asins` | Array | ASINs or URLs for product detail |
| `category` | Array | Category for best sellers and new releases |
| `sellerIds` | Array | Seller IDs for storefront mode |
| `marketplace` | String | Which Amazon site, `com`, `co.uk`, `in`, `de`, and so on |
| `maxItems` | Integer | Hard cap on rows for the run |
| `maxPagesPerQuery` | Integer | Page depth for list modes |

## Example output

```json
{
  "title": "Sony WH-1000XM5 Wireless Noise Cancelling Headphones",
  "price": 328.0,
  "currency": "USD",
  "rating": 4.6,
  "reviewsCount": 15234,
  "asin": "B09XS7JWHH",
  "brand": "Sony",
  "availability": "In Stock",
  "images": ["https://m.media-amazon.com/images/I/..."],
  "bestSellerRank": [{ "category": "Electronics", "rank": 42 }],
  "url": "https://www.amazon.com/dp/B09XS7JWHH"
}
```

## Pricing

Per event, so blocked and empty pages cost you nothing.

| Event | Price |
|-------|-------|
| Actor start | $0.01 |
| Result (search, list, suggestion row) | $0.002 |
| Product detail | $0.0075 |

## Running it

The actor lives on the [Apify Store](https://apify.com/automation_craft/amazon-data-scraper). Pick a mode, give it the matching input, choose a marketplace, and run. Results export as JSON, CSV, or Excel, or over the API.

## Other scrapers I've built

- [Airbnb Scraper](https://github.com/trivikrama-madhusudhana/airbnb-scraper), for listings, prices, calendars, and reviews
- [G2 Reviews Scraper](https://github.com/trivikrama-madhusudhana/g2-reviews-scraper), with optional AI summaries
- [Google Trends Scraper](https://github.com/trivikrama-madhusudhana/google-trends-scraper), for interest, comparison, and trending now
- [ShopBack and Affiliate Network Detector](https://github.com/trivikrama-madhusudhana/affiliate-network-detector)

## About

I build web scrapers that run on Apify, priced so you only pay for results. All of them are on my [Apify Store profile](https://apify.com/automation_craft).

## License

Docs under MIT. The actor source is proprietary and runs on Apify.
