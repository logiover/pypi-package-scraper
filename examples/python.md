# Python — PyPI Package Scraper

Use the official [`apify-client`](https://pypi.org/project/apify-client/) to call the hosted **[PyPI Package Scraper](https://apify.com/logiover/pypi-package-scraper)**. Client code only — the Actor runs on Apify.

## Install

```bash
pip install apify-client
```

## Fetch top packages and iterate

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/pypi-package-scraper").call(run_input={
    "mode": "topPackages",
    "topN": 200,
})

for p in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(p["name"], p["version"], p.get("recentDownloads"), p.get("license"))
```

## Audit a requirements list into a DataFrame

```python
import json
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/pypi-package-scraper").call(run_input={
    "mode": "packages",
    "packages": ["requests", "numpy", "pandas", "flask", "django", "fastapi"],
})

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
df = pd.DataFrame(items)
df["dep_count"] = df["requiresDist"].apply(lambda s: len(json.loads(s)) if s else 0)
print(df[["name", "version", "license", "requiresPython", "dep_count", "recentDownloads"]])
```

## Track download trends over time

```python
run = client.actor("logiover/pypi-package-scraper").call(run_input={
    "mode": "topPackages",
    "topN": 500,
})
items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
df = pd.DataFrame(items)[["name", "recentDownloads", "scrapedAt"]]
df.to_csv("pypi_downloads_snapshot.csv", index=False)  # diff against next week's run
print(df.sort_values("recentDownloads", ascending=False).head(10))
```

➡️ More: [`cli.md`](cli.md) · [`api-curl.md`](api-curl.md) · [`javascript.md`](javascript.md)
