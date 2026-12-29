<p align="center">
  <a href="https://scrapfly.io/scrapers/etsy"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Etsy Scraper for Python. Shops, products and search." width="100%">
  </picture></a>
</p>

# Etsy Scraper for Python

Start from a filtered Etsy results URL with `scrape_search`. Use `scrape_product` for listing URLs or `scrape_shop` for storefronts.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-etsy-com-product-review-data) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/etsy-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [etsy.py](etsy.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_product` | `urls` | None |
| `scrape_search` | `url` | `max_pages` |
| `scrape_shop` | `urls` | None |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"url": "URL", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "productLink": {"type": ["string", "null"]},
      "productTitle": {"type": "string"},
      "productImage": {"type": ["string", "null"]},
      "seller": {"type": ["string", "null"]},
      "listingType": {"type": "string"},
      "productRate": {"type": ["number", "null"]},
      "numberOfReviews": {"type": ["integer", "null"]},
      "freeShipping": {"type": "string"},
      "productPrice": {"type": ["number", "null"]},
      "priceCurrency": {"type": "string"},
      "discount": {"type": "string"}
    }
  }
}
```

<details>
<summary><code>scrape_product</code> · @type, @context, url, name</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "@type": {"type": "string"},
      "@context": {"type": "string"},
      "url": {"type": "string"},
      "name": {"type": "string"},
      "sku": {"type": "string"},
      "gtin": {"type": "string"},
      "description": {"type": "string"},
      "category": {"type": "string"},
      "logo": {"type": "string"},
      "reviews": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "@type": {"type": "string"},
            "datePublished": {"type": "string"},
            "reviewBody": {"type": "string"}
          }
        }
      },
      "material": {"type": "string"}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_shop</code> · @type, @context, url, itemListElement</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "@type": {"type": "string"},
      "@context": {"type": "string"},
      "url": {"type": "string"},
      "itemListElement": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "@context": {"type": "string"},
            "@type": {"type": "string"},
            "image": {"type": "string"},
            "name": {"type": "string"},
            "url": {"type": "string"},
            "brand": {
              "type": "object",
              "properties": {"@type": {"type": "string"}, "name": {"type": "string"}}
            },
            "offers": {
              "type": "object",
              "properties": {
                "@type": {"type": "string"},
                "price": {"type": "string"},
                "priceCurrency": {"type": "string"}
              }
            },
            "position": {"type": "integer"}
          }
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/etsy-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
