<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=amazon-scraper"><img src="images/banner.png" alt="Amazon Scraper API by Piloterr – scrape Amazon data as JSON" width="100%"></a>
</p>

# Amazon Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=amazon-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Amazon Scraper API** lets you extract public data from Amazon as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Amazon Product API** — Amazon product API: from an ASIN, get title, price, stock, images, features, variants and seller, to fill a catalog or track a product.
- **Amazon Product Offer API** — Amazon offers API: from an ASIN, list the sellers of a product with price, seller rating and delivery, to compare offers or watch resellers.
- **Amazon Search API** — Amazon search API: from a keyword, list the products of a results page with ASIN, price, rating and review count, to track rankings and prices.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Amazon Product API](#amazon-product-api) | `/v2/amazon/product` | 100 | Amazon product API |
| [Amazon Product Offer API](#amazon-product-offer-api) | `/v2/amazon/product/offer` | 100 | Amazon offers API |
| [Amazon Search API](#amazon-search-api) | `/v2/amazon/search` | 100 | Amazon search API |

## Table of contents

- [How it works](#how-it-works)
- [Amazon Product API](#amazon-product-api)
- [Amazon Product Offer API](#amazon-product-offer-api)
- [Amazon Search API](#amazon-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=amazon-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Amazon Product API

Amazon product API: from an ASIN, get title, price, stock, images, features, variants and seller, to fill a catalog or track a product.

`GET | POST https://api.piloterr.com/v2/amazon/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Amazon product ASIN (Amazon Standard Identification Number) to retrieve full product details for. |
| `domain` | string | — | Amazon domain extension to query. Controls which Amazon marketplace is targeted. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/amazon/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "B00004OCIP",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type AmazonProduct = {
  url?: string;
  asin?: string;
  image?: string;
  price?: number;
  stock?: string;
  title?: string;
  coupon?: unknown;
  images?: {
    url?: string;
    type?: string;
    width?: number;
    height?: number;
  }[];
  currency?: string;
  features?: unknown[];
  variants?: {
    asin?: string;
    title?: string;
  }[];
  description?: unknown;
  product_information?: {
    isbn10?: string;
    isbn13?: string;
    edition?: string;
    language?: string;
    publisher?: string;
    dimensions?: string;
    item_weight?: string;
    reading_age?: string;
    print_length?: string;
    customer_reviews?: {
      stars?: string;
      ratings_count?: number;
    };
    publication_date?: string;
    best_sellers_rank?: string[];
  };
  merchant_information?: {
    seller_name?: string;
  };
};

const params = new URLSearchParams({
  "query": "B00004OCIP",
});

const response = await fetch(`https://api.piloterr.com/v2/amazon/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as AmazonProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/amazon/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "B00004OCIP"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "url": "https://www.amazon.com/dp/0143127748",
  "asin": "0143127748",
  "image": "https://m.media-amazon.com/images/I/71Ha3OShqSL._AC_SL1500_.jpg",
  "price": 14.62,
  "stock": "In Stock",
  "title": "The Body Keeps the Score: Brain, Mind, and Body in the Healing of Trauma",
  "coupon": null,
  "images": [
    {
      "url": "https://m.media-amazon.com/images/I/71Ha3OShqSL._AC_SL1500_.jpg",
      "type": "main",
      "width": 342,
      "height": 223
    }
  ],
  "currency": "$",
  "features": [],
  "variants": [
    {
      "asin": "B00G3L1C2K",
      "title": "Kindle"
    },
    {
      "asin": "B08TX585RN",
      "title": "Audiobook"
    }
  ],
  "description": null,
  "product_information": {
    "isbn10": "0143127748",
    "isbn13": "978-0143127741",
    "edition": "Reprint",
    "language": "English",
    "publisher": "Penguin Books",
    "dimensions": "1.1 x 5.4 x 8.4 inches",
    "item_weight": "14.4 ounces",
    "reading_age": "18 years and up",
    "print_length": "464 pages",
    "customer_reviews": {
      "stars": "4.8 out of 5 stars",
      "ratings_count": 85978
    },
    "publication_date": "September 8, 2015",
    "best_sellers_rank": [
      "#175 in Books",
      "#100 in Books)#1 inPost-Traumatic Stress#1 inAnxiety#1 inPopular Psychology Pathologies"
    ]
  },
  "merchant_information": {
    "seller_name": "example"
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `url` | string | Product page on the chosen marketplace. |
| `asin` | string | Amazon product code that was requested. |
| `image` | string | Main image URL. |
| `price` | number | Buy box price, or null when the page shows none. |
| `stock` | string | Availability message, in the language of the marketplace. |
| `title` | string | Product title. |
| `coupon` | null | Coupon percentage when one is shown, or null. |
| `images[]` | object[] | Gallery: url, type (main or gallery), width and height. |
| `images[].url` | string |  |
| `images[].type` | string |  |
| `images[].width` | integer |  |
| `images[].height` | integer |  |
| `currency` | string | Currency symbol or code of the price, or null. |
| `features` | any[] | Bullet points of the listing. |
| `variants[]` | object[] | Other versions of the product: asin and title. |
| `variants[].asin` | string |  |
| `variants[].title` | string |  |
| `description` | null | Product description text, or null. |
| `product_information` | object | Detail table of the page. Keys depend on the category and the marketplace language. |
| `product_information.isbn10` | string |  |
| `product_information.isbn13` | string |  |
| `product_information.edition` | string |  |
| `product_information.language` | string |  |
| `product_information.publisher` | string |  |
| `product_information.dimensions` | string |  |

## Amazon Product Offer API

Amazon offers API: from an ASIN, list the sellers of a product with price, seller rating and delivery, to compare offers or watch resellers.

`GET | POST https://api.piloterr.com/v2/amazon/product/offer` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Amazon product ASIN (Amazon Standard Identification Number) to retrieve seller offers for. |
| `domain` | string | — | Amazon domain extension to query. Controls which Amazon marketplace is targeted. |
| `page` | number | — | Page number of the offer list, for products with many sellers. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/amazon/product/offer",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "B00004OCIP",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type AmazonProductOffer = {
  results?: {
    asin?: string;
    price?: number;
    currency?: string;
    seller_url?: string;
    seller_name?: string;
    delivery_info?: {
      time?: string;
      type?: string;
      price?: string;
      benefit_program_id?: string;
    };
    seller_rating?: string;
    discount_percentage?: number;
  }[];
};

const params = new URLSearchParams({
  "query": "B00004OCIP",
});

const response = await fetch(`https://api.piloterr.com/v2/amazon/product/offer?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as AmazonProductOffer;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/amazon/product/offer
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "B00004OCIP"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "asin": "B00004OCIP",
      "price": 11.61,
      "currency": "$",
      "seller_url": "https://www.amazon.com/gp/aag/main?ie=UTF8&seller=AN4I2SRHUJFLY&isAmazonFulfilled=1&asin=B00004OCIP&ref_=olp_merch_name_0",
      "seller_name": "example",
      "delivery_info": {
        "time": "Friday, January 8",
        "type": "Delivery",
        "price": "$9.71",
        "benefit_program_id": "PAID_SHIPPING_TLC_SHIPCOST"
      },
      "seller_rating": "5.0 out of 5 stars (768 ratings) 96% positive over last 12 months",
      "discount_percentage": 0
    },
    {
      "asin": "B00004OCIP",
      "price": 11.69,
      "currency": "$",
      "seller_url": "https://www.amazon.com/gp/aag/main?ie=UTF8&seller=A2LYX7FKX6AP16&isAmazonFulfilled=1&asin=B00004OCIP&ref_=olp_merch_name_1",
      "seller_name": "example",
      "delivery_info": {
        "time": "Tuesday, January 12",
        "type": "Delivery",
        "price": "$9.71",
        "benefit_program_id": "PAID_SHIPPING_TLC_SHIPCOST"
      },
      "seller_rating": "5.0 out of 5 stars (202310 ratings) 99% positive over last 12 months",
      "discount_percentage": 0
    }
  ]
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Offers: asin, price, currency, seller_name, seller_url, seller_rating when shown, delivery_info and discount_percentage. |
| `results[].asin` | string |  |
| `results[].price` | number |  |
| `results[].currency` | string |  |
| `results[].seller_url` | string |  |
| `results[].seller_name` | string |  |
| `results[].delivery_info` | object |  |
| `results[].seller_rating` | string |  |
| `results[].discount_percentage` | integer |  |

## Amazon Search API

Amazon search API: from a keyword, list the products of a results page with ASIN, price, rating and review count, to track rankings and prices.

`GET | POST https://api.piloterr.com/v2/amazon/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword or phrase to search for products on Amazon. |
| `domain` | string | — | Amazon domain extension to query. Controls which Amazon marketplace is searched. |
| `page` | number | — | Page number of the search results. The number of results per page varies. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/amazon/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "mechanical keyboard",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type AmazonSearch = {
  url?: string;
  asin?: string;
  image?: string;
  price?: number;
  title?: string;
  rating?: number;
  real_price?: number;
  reviews_count?: number;
}[];

const params = new URLSearchParams({
  "query": "mechanical keyboard",
});

const response = await fetch(`https://api.piloterr.com/v2/amazon/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as AmazonSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/amazon/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "mechanical keyboard"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
[
  {
    "url": "https://www.amazon.com/Brooks-Adrenaline-Supportive-Running-Walking/dp/B0DM37H7G6/ref=sr_1_1",
    "asin": "B0DM37H7G6",
    "image": "https://m.media-amazon.com/images/I/81TMcoN7-PL._AC_UL320_.jpg",
    "price": 109.95,
    "title": "Brooks Men's Adrenaline GTS 25 Running Shoe",
    "rating": 4.6,
    "real_price": null,
    "reviews_count": 3736
  },
  {
    "url": "https://www.amazon.com/Brooks-Womens-Neutral-Running-Walking/dp/B0FP79KY1S/ref=sr_1_2",
    "asin": "B0FP79KY1S",
    "image": "https://m.media-amazon.com/images/I/71a-3P-qHlL._AC_UL320_.jpg",
    "price": 149.95,
    "title": "Brooks Women’s Ghost 18 Running Shoe",
    "rating": 4.5,
    "real_price": null,
    "reviews_count": 1526
  }
]
```

### Response fields

| Field | Type | Description |
|---|---|---|

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Product Offer | Search |
|---|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`product-offer`](examples/curl/product_offer.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`product-offer`](examples/php/product_offer.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`product-offer`](examples/csharp/ProductOffer.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`product-offer`](examples/go/product_offer.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`product-offer`](examples/java/ProductOfferExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`product-offer`](examples/ruby/product_offer.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`product-offer`](examples/nodejs/product_offer.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Amazon plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=amazon-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Amazon?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/amazon/product` **100**, `/v2/amazon/product/offer` **100**, `/v2/amazon/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=amazon-scraper) for plans.

### What data does the Amazon API return?

Each endpoint returns structured JSON: **Amazon Product** — `url`, `asin`, `image`, `price`, `stock`, `title`; **Amazon Product Offer** — `results[]`, `results[].asin`, `results[].price`, `results[].currency`, `results[].seller_url`, `results[].seller_name`; **Amazon Search** — see the reference.

### How do I paginate Amazon results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I target a specific country or language?

Yes, use `domain` — see the parameter tables above for accepted values.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=amazon-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=amazon-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=amazon-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=amazon-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Amazon is a trademark of its respective owner. This repository is not affiliated with or endorsed by Amazon. Examples are released under the MIT license.</sub>
