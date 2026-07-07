[Autotrader Com Fast Cheap Scraper](https://apify.com/dr.ollie/autotrader-com-fast-cheap-scraper?fpr=data)

# Autotrader.com Scraper

Scrape car listings from [autotrader.com](https://www.autotrader.com) with flexible input options (model, direct URLs, max results, and more). Runs both locally and on Apify.

## Features

- Scrape listings for any car model or from custom URLs
- Handles pagination and infinite scroll
- Outputs as html, csv, json, etc.
- Configurable maximum results to manage costs
- Supports multiple optional input parameters (see below)

## Input Parameters

Configure either via Raw Search (Model, make, zip) or via specific Start URL.

```
{
  "model": "Camry",
  "make": "TOYOTA",
  "zip": "90210",
  "startUrls": [
    {"url": "https://www.autotrader.com/cars-for-sale/all-cars?makeCodeList=TOYOTA&zip=90210"}
  ],
  "maxResults": 100
}
```

model (string, optional): Model name, e.g., "Camry".
make (string, optional): Brand name, e.g., "TOYOTA" (default: TOYOTA).
zip (string, optional): U.S. ZIP code for location (default: 90210).
startUrls (array, optional): Direct search or detail URLs.
maxResults (integer, optional): Maximum number of results to retrieve (default: 1000).
If both startUrls and model/make are empty, a default Toyota search will be used.

### Parameter Description

- **model** *(string, optional)*: Model name, e.g., "Camry".
- **make** *(string, optional)*:Brand name, e.g., "TOYOTA" (default: TOYOTA).
- **zip** *(string, optional)*: U.S. ZIP code for location (default: 90210).
- **startUrls** *(lijst, optional)*:  Direct search or detail URLs.
- **maxResults** *(integer, optional)*: aximum number of results to retrieve (default: 1000).

*If both startUrls and model/make are empty, a default Toyota search will be used*

## Output

- Results are stored in the Apify output and can be downloaded as CSV, HTML, JSON, Excel, etc.
- Every result contains: `title`, `link`, `price`, `mileage`, `sourceUrl`.
- Maximum speed: this scraper is the fastest solution on the market, ideal for screening listings. For more detail, simply use the URL to visit the offer directly.

## Pricing

**This actor is the most affordable Autotrader scraper on Apify.**

- **Free tier:** Up to 20 listings per run
- **Pay-per-result:** $1 per 500 listings (Marketplace default)

All billing and limits are handled securely by Apify Marketplace. You only pay for what you use!

**Subscription or enterprise plans (for higher volumes, API or whitelabel access) are available on request.** Please contact us if you need a custom solution or monthly plan.