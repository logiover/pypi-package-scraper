# Apify CLI — PyPI Package Scraper

Run the hosted **[PyPI Package Scraper](https://apify.com/logiover/pypi-package-scraper)** from your terminal. No scraper code lives here — the CLI just calls the Actor on Apify.

## Install & log in

```bash
npm i -g apify-cli
apify login   # paste your Apify API token (Apify Console → Settings → Integrations)
```

## Top packages (zero config)

```bash
apify call logiover/pypi-package-scraper
```

## Top N by download rank

```bash
apify call logiover/pypi-package-scraper \
  --input='{ "mode": "topPackages", "topN": 200, "maxResults": 200 }'
```

## Enrich a specific package list (SBOM-style audit)

```bash
apify call logiover/pypi-package-scraper \
  --input='{ "mode": "packages", "packages": ["requests", "numpy", "pandas", "flask", "django", "fastapi", "pydantic", "boto3"] }'
```

## Single package detail

```bash
apify call logiover/pypi-package-scraper \
  --input='{ "mode": "packageDetail", "packages": ["httpx"] }'
```

## Download the dataset

```bash
apify datasets get-items <DATASET_ID> --format=csv > packages.csv
apify datasets get-items <DATASET_ID> --format=json > packages.json
```

➡️ More: [`api-curl.md`](api-curl.md) · [`javascript.md`](javascript.md) · [`python.md`](python.md)
