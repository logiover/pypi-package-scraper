# PyPI Package Scraper — Downloads, Dependencies, Metadata & Version Intel (No API Key)

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/pypi-package-scraper)
[![Run on Apify](https://img.shields.io/badge/▶️_Run_on-Apify-1C7ED6?logo=apify&logoColor=white)](https://apify.com/logiover/pypi-package-scraper)
![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)
![No login](https://img.shields.io/badge/No%20login-required-2ea44f)
![Developer data](https://img.shields.io/badge/Category-Developer%20Data-8B5CF6)
![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)

> ### ▶️ [**Run PyPI Package Scraper on Apify →**](https://apify.com/logiover/pypi-package-scraper)
> This repository is **documentation only**. The scraper runs as a hosted Actor on the Apify platform — click **Try for free**, no code or install required.

Extract rich Python package intelligence from **PyPI** — **latest version, author, license, dependencies, Python requirements, release date and 30-day download counts** — as clean, structured JSON. This **PyPI scraper** can pull the most-downloaded packages by rank, or enrich an explicit list of package names (paste your `requirements.txt` and get a full metadata audit). **No API key, no login, no setup** — run it with empty input for the top packages, or feed it your own list.

Whether you are mapping the Python ecosystem, auditing dependency licenses, tracking download trends over time, or fingerprinting a tech stack for lead generation, this Actor gives you bulk PyPI metadata without touching the UI. Results stream into an Apify dataset and export to JSON, CSV, Excel or XML.

---

## 📋 What you get (output fields)

One row per package:

| Field | Description |
|-------|-------------|
| `name` | PyPI package name (e.g. `requests`) |
| `version` | Latest published version (e.g. `2.31.0`) |
| `summary` | One-line description from the package metadata |
| `author` / `authorEmail` | Primary author name and contact email (if provided) |
| `license` | License name / SPDX identifier (e.g. `MIT`, `Apache 2.0`) |
| `homePage` | Project homepage URL |
| `projectUrls` | JSON map of named project URLs (Source, Docs, Tracker…) |
| `requiresDist` | JSON array of dependency specifiers |
| `requiresPython` | Python version constraint (e.g. `>=3.8`) |
| `keywords` | Comma-separated keyword tags |
| `releaseDate` | ISO 8601 upload timestamp of the latest release |
| `recentDownloads` | 30-day download count |
| `classifiers` | JSON array of Trove classifiers (language, topic, license) |
| `pypiUrl` | Direct PyPI project page URL |
| `scrapedAt` | ISO 8601 timestamp when the record was collected |

## 💡 Use cases

- **Dependency & license auditing** — pull metadata for every package in a `requirements.txt` and flag missing licenses or incompatible Python requirements (SBOM-style).
- **Ecosystem mapping** — grab the top N most-downloaded packages and group them by classifier (web, ML, data…) to visualize the Python landscape.
- **Download trend tracking** — run weekly and diff `recentDownloads` to spot packages gaining or losing momentum.
- **Tech-stack fingerprinting** — enrich packages detected via import analysis to get author, homepage and project URLs.
- **OSS intelligence & outreach** — identify the most active PyPI maintainers and their contact emails for partnership or recruitment.
- **Market sizing** — measure how widely a package or category is downloaded each month to validate demand.

## 🚀 Quick start — four ways to run it

### 1. Apify Console (no code)
Open the **[PyPI Package Scraper](https://apify.com/logiover/pypi-package-scraper)**, click **Try for free**, and hit **Start**. With the default input it fetches the top most-downloaded packages, fully enriched. No API key, no login.

### 2. Apify CLI
```bash
npm i -g apify-cli
apify login
apify call logiover/pypi-package-scraper --input='{ "mode": "topPackages", "topN": 200 }'
```

### 3. API / cURL
```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~pypi-package-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "packages", "packages": ["requests", "numpy", "pandas", "flask", "django"] }'
```

### 4. Apify client (JavaScript / Python)
See [`examples/javascript.md`](examples/javascript.md) and [`examples/python.md`](examples/python.md). More: [`examples/cli.md`](examples/cli.md) · [`examples/api-curl.md`](examples/api-curl.md).

## ⚙️ Input

Runs with **zero configuration** (top packages). Everything below is optional.

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| `mode` | select | `topPackages` (most-downloaded, by rank), `packages` (your name list), or `packageDetail` (single package). | `topPackages` |
| `packages` | array | List of PyPI package names for `packages` / `packageDetail` modes, e.g. `["requests", "numpy"]`. | `[]` |
| `topN` | integer | Number of top packages to fetch in `topPackages` mode (1–5000). | `100` |
| `maxResults` | integer | Hard cap on total output records (1–10000). | `1000` |
| `proxyConfiguration` | object | Proxy settings (optional). Automatic Apify Proxy is recommended. | AUTO |

## 📤 Output

One row per package, exportable to JSON, CSV, Excel or XML. Sample record:

```json
{
  "name": "requests",
  "version": "2.31.0",
  "summary": "Python HTTP for Humans.",
  "author": "Kenneth Reitz",
  "authorEmail": "me@kennethreitz.org",
  "license": "Apache 2.0",
  "homePage": "https://requests.readthedocs.io",
  "projectUrls": "{\"Documentation\":\"https://requests.readthedocs.io\",\"Source\":\"https://github.com/psf/requests\"}",
  "requiresDist": "[\"charset-normalizer<4,>=2\",\"idna<4,>=2.5\",\"urllib3<3,>=1.21.1\",\"certifi>=2017.4.17\"]",
  "requiresPython": ">=3.7",
  "keywords": "requests, http, https, rest, api",
  "releaseDate": "2023-05-22T15:12:44",
  "recentDownloads": 87432109,
  "pypiUrl": "https://pypi.org/project/requests/",
  "classifiers": "[\"License :: OSI Approved :: Apache Software License\",\"Programming Language :: Python :: 3\"]",
  "scrapedAt": "2026-07-08T10:00:00.000Z"
}
```

> **Note:** structured fields (`projectUrls`, `requiresDist`, `classifiers`) are returned as compact JSON strings for clean tabular export — parse them with `JSON.parse()` / `json.loads()` in your code.

## 🔌 Integrations & automation

Everything runs on Apify, so you can:

- **Schedule** a weekly run and compare `recentDownloads` over time to detect trend shifts.
- **Webhooks** — POST to your endpoint when a run finishes.
- **Google Sheets / Airtable / S3** — stream package rows into a spreadsheet, base or bucket.
- **Zapier · Make · n8n · Pipedream** — enrich a CRM, update a Notion database, or send alerts on new packages.
- **MCP / AI agents** — call the Actor from Claude or any MCP-compatible agent to fetch and filter package data on demand.

## 📁 Export formats

Datasets download as **CSV, JSON, JSONL, Excel (XLSX)** and **XML** — from the Apify Console or via the API. Pull straight into a pandas DataFrame with the Python client.

## ❓ FAQ

### Does this PyPI scraper require an API key?
No. It runs without any PyPI account, API key or login — just pick a mode and start the Actor.

### How do I scrape the top PyPI packages vs. my own list?
Use `mode: topPackages` with `topN` to get the most-downloaded packages by rank, or `mode: packages` with a `packages` list to enrich a specific set (e.g. your `requirements.txt`).

### How many packages can I scrape in one run?
`topPackages` supports up to 5,000 packages per run; `packages` accepts any list size, capped by `maxResults` (max 10,000).

### Why is `recentDownloads` null for some packages?
Very new packages (under 30 days old) or those with extremely low usage may have no recent download figure yet — the field is `null` rather than `0` in those cases.

### Why are `requiresDist`, `projectUrls` and `classifiers` JSON strings?
They are returned as compact JSON strings so every field stays primitive for clean CSV/Excel export. Parse them with `JSON.parse()` (JS) or `json.loads()` (Python) downstream.

### Can I filter by license or Python version?
Apply those filters in your downstream tool (pandas, Google Sheets, a Zapier step) using the `license`, `classifiers` and `requiresPython` fields.

### How do I export PyPI data to Excel or CSV?
Open the run's dataset in the Apify Console (or use the API) and download as CSV, JSON, JSONL, Excel or XML.

### Can I build a dependency tree?
Yes — parse `requiresDist` as JSON to extract each package's dependency specifiers, then recurse over those names in `packages` mode.

### Is the data up to date?
The Actor fetches live package metadata and recent download figures on every run, so results reflect the current state of the index.

### Is scraping PyPI legal?
This Actor accesses only publicly available data from the Python Package Index — package metadata and aggregate download statistics that are published for programmatic access. No authentication is bypassed. Ensure your use complies with PyPI's Terms of Use and applicable data-protection rules.

## 🔗 Related actors by logiover

- [GitHub Activity Scraper](https://apify.com/logiover/github-activity-scraper) — commits, releases, issues and PRs for any repository.
- [CVE Advisory Scraper](https://apify.com/logiover/cve-advisory-scraper) — cross-reference package names against known security advisories.

👉 Browse all **[logiover scrapers on Apify Store](https://apify.com/logiover)** — 180+ actors across developer data, real estate, jobs, crypto, social media & B2B data.

---

📄 **Documentation only** — this repo contains no scraper source code. The Actor runs on the Apify platform.
▶️ **Run it:** https://apify.com/logiover/pypi-package-scraper

_Licensed under the [MIT License](LICENSE) · © 2026 logiover. PyPI is a service of the Python Software Foundation. This project is not affiliated with or endorsed by the PSF._
