<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=playasia-scraper"><img src="images/banner.png" alt="Play-Asia Scraper API by Piloterr – scrape Play-Asia data as JSON" width="100%"></a>
</p>

# Play-Asia Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=playasia-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Play-Asia Scraper API** lets you extract public data from Play-Asia as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Play-Asia Product API** — Get one Play-Asia product by URL or catalog code: title, price, currency, brand, stock status, image, stock number and description.
- **Play-Asia Search API** — Search Play-Asia by keyword or search URL and get the products of the first result page with price, currency, image and discount badge.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Play-Asia Product API](#play-asia-product-api) | `/v2/playasia/product` | 100 | Get one Play-Asia product by URL or catalog code |
| [Play-Asia Search API](#play-asia-search-api) | `/v2/playasia/search` | 100 | Search Play-Asia by keyword or search URL and get the products of the first result page with price, currency, image and discount badge. |

## Table of contents

- [How it works](#how-it-works)
- [Play-Asia Product API](#play-asia-product-api)
- [Play-Asia Search API](#play-asia-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=playasia-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Play-Asia Product API

Get one Play-Asia product by URL or catalog code: title, price, currency, brand, stock status, image, stock number and description.

`GET | POST https://api.piloterr.com/v2/playasia/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A Play-Asia product URL, or the catalog code that ends it after /13/. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/playasia/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "70k1i3",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type PlayAsiaProduct = {
  id?: string;
  sku?: string;
  url?: string;
  brand?: string;
  image?: string;
  price?: number;
  title?: string;
  currency?: string;
  in_stock?: boolean;
  description?: string;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "70k1i3",
});

const response = await fetch(`https://api.piloterr.com/v2/playasia/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as PlayAsiaProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/playasia/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "70k1i3"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "70k1i3",
  "sku": "935067",
  "url": "https://www.play-asia.com/en/the-legend-of-zelda-ocarina-of-time-multi-language/13/70k1i3",
  "brand": "Nintendo",
  "image": "https://s.pacn.ws/1/p/1fy/the-legend-of-zelda-ocarina-of-time-multilanguage-935067.18.jpg?v=tl2qm3",
  "price": 62.84,
  "title": "The Legend of Zelda: Ocarina of Time (Multi-Language)",
  "currency": "EUR",
  "in_stock": true,
  "description": "Step into one of the most influential adventures ever created in The Legend of Zelda: Ocarina of Time, the landmark action-adventure game…",
  "price_display": "€62.84"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Play-Asia catalog code. |
| `sku` | string | Play-Asia stock number. |
| `url` | string | Canonical URL of the product page. |
| `brand` | string | Brand, when the page names one. |
| `image` | string | URL of the main product image. |
| `price` | number | Price shown on the page. |
| `title` | string | Product name. |
| `currency` | string | Currency code of the price, such as EUR. |
| `in_stock` | boolean | True when the page marks the product in stock; null when it does not say. |
| `description` | string | Product text as plain text. |
| `price_display` | string | Price with its currency symbol. |

## Play-Asia Search API

Search Play-Asia by keyword or search URL and get the products of the first result page with price, currency, image and discount badge.

`GET | POST https://api.piloterr.com/v2/playasia/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword, or a Play-Asia search URL. |
| `page` | number | — | Result page. Only page 1 is available; a higher number returns 404. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/playasia/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "zelda",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type PlayAsiaSearch = {
  results?: {
    id?: string;
    sku?: string;
    url?: string;
    image?: string;
    price?: number;
    title?: string;
    currency?: string;
    discount?: unknown;
    price_display?: string;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "zelda",
});

const response = await fetch(`https://api.piloterr.com/v2/playasia/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as PlayAsiaSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/playasia/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "zelda"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "70kf8z",
      "sku": "952883",
      "url": "https://www.play-asia.com/en/nintendo-switch-2-pro-controller-the-legend-of-zelda-40th-annive/13/70kf8z",
      "image": "https://s.pacn.ws/1/p/1gx/nintendo-switch-2-pro-controller-the-legend-of-zelda-40th-anniv-952883.1.jpg?v=tl2x83&width=300&crop=1000,1000",
      "price": 169.22,
      "title": "Nintendo Switch 2 Pro Controller (The Legend of Zelda 40th Anniversary Edition) (Japan)",
      "currency": "EUR",
      "discount": null,
      "price_display": "€169.22"
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 36,
    "total_pages": 29,
    "total_results": 1021
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | One entry per product: id, sku, title, url, image, price, price_display, currency and discount. |
| `results[].id` | string |  |
| `results[].sku` | string |  |
| `results[].url` | string |  |
| `results[].image` | string |  |
| `results[].price` | number |  |
| `results[].title` | string |  |
| `results[].currency` | string |  |
| `results[].discount` | null |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages and next. next is always null. |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Play-Asia plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=playasia-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Play-Asia?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/playasia/product` **100**, `/v2/playasia/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=playasia-scraper) for plans.

### What data does the Play-Asia API return?

Each endpoint returns structured JSON: **Play-Asia Product** — `id`, `sku`, `url`, `brand`, `image`, `price`; **Play-Asia Search** — `results[]`, `results[].id`, `results[].sku`, `results[].url`, `results[].image`, `results[].price`.

### How do I paginate Play-Asia results?

Use the `page` parameter and keep requesting while the response indicates more results.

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

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=playasia-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=playasia-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=playasia-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=playasia-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Play-Asia is a trademark of its respective owner. This repository is not affiliated with or endorsed by Play-Asia. Examples are released under the MIT license.</sub>
