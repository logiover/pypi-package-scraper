# API / cURL — PyPI Package Scraper

Call the hosted **[PyPI Package Scraper](https://apify.com/logiover/pypi-package-scraper)** over the Apify REST API. Replace `YOUR_TOKEN` with your Apify API token.

## Run and get dataset items in one call (synchronous)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~pypi-package-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "topPackages", "topN": 100 }'
```

The response is a JSON array of package records with version, license, dependencies and download counts.

## Enrich a specific list

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~pypi-package-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "packages", "packages": ["requests", "numpy", "pandas"] }'
```

## Start async, then download as CSV

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/logiover~pypi-package-scraper/runs?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "topPackages", "topN": 500 }')

DATASET_ID=$(echo "$RUN" | jq -r '.data.defaultDatasetId')

curl "https://api.apify.com/v2/datasets/$DATASET_ID/items?format=csv&token=YOUR_TOKEN" -o packages.csv
```

## Export formats

Add `format=` to the dataset items endpoint: `json`, `csv`, `xlsx`, `xml`, or `jsonl`.

```bash
curl "https://api.apify.com/v2/datasets/$DATASET_ID/items?format=xlsx&token=YOUR_TOKEN" -o packages.xlsx
```

➡️ More: [`cli.md`](cli.md) · [`javascript.md`](javascript.md) · [`python.md`](python.md)
