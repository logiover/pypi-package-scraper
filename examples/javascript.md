# JavaScript — PyPI Package Scraper

Use the official [`apify-client`](https://www.npmjs.com/package/apify-client) to call the hosted **[PyPI Package Scraper](https://apify.com/logiover/pypi-package-scraper)**. Client code only — the scraper runs on Apify.

## Install

```bash
npm install apify-client
```

## Fetch the top packages

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });

const run = await client.actor('logiover/pypi-package-scraper').call({
  mode: 'topPackages',
  topN: 200,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const p of items.slice(0, 10)) {
  console.log(`${p.name}@${p.version} — ${p.recentDownloads} downloads/30d — ${p.license}`);
}
```

## Audit a requirements list and parse dependencies

```javascript
const run = await client.actor('logiover/pypi-package-scraper').call({
  mode: 'packages',
  packages: ['requests', 'numpy', 'pandas', 'flask', 'django'],
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const p of items) {
  const deps = JSON.parse(p.requiresDist ?? '[]');
  console.log(`${p.name} (${p.license}, py ${p.requiresPython}) → ${deps.length} deps`);
}
```

## Find permissive high-usage packages

```javascript
const run = await client.actor('logiover/pypi-package-scraper').call({
  mode: 'topPackages',
  topN: 500,
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
const permissive = items.filter(
  (p) => /MIT|Apache|BSD/i.test(p.license ?? '') && (p.recentDownloads ?? 0) > 1_000_000,
);
console.log('Permissive + popular:', permissive.map((p) => p.name));
```

➡️ More: [`cli.md`](cli.md) · [`api-curl.md`](api-curl.md) · [`python.md`](python.md)
