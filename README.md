<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-boj</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-boj/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-boj/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-boj/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-boj?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/boj/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-boj</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Python VGI worker for Bank of Japan statistics. It exposes five typed SQL
functions with discovery metadata, original source values and HTTP bearer authentication.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/boj/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'boj' AS boj (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-boj@v0.2.0 vgi-boj-worker'
);

-- List curated BoJ interest- and exchange-rate databases (no network
-- request)
SELECT database, name
FROM boj.main.datasets(query := 'rate')
ORDER BY database;

-- Discover BoJ series metadata
SELECT series_code, name, frequency
FROM boj.main.series('IR01')
ORDER BY series_code;

-- Discover BoJ hierarchy headings
SELECT name, layer1, layer2
FROM boj.main.layers('IR01')
ORDER BY layer1, layer2, name;
```

## Documentation

- **[Orchard: vgi-boj](https://query.farm/products/orchard/connectors/boj/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/boj/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm

### Discover database and series codes

```sql
SELECT database, name, source_url FROM boj.main.datasets() ORDER BY database;
SELECT series_code, name FROM boj.main.series('IR01') ORDER BY series_code;
```

`datasets()` is a curated starting list, not the full database catalog. The
[official API manual](https://www.stat-search.boj.or.jp/info/api_manual_en.pdf)
lists all database codes. Pass the `database` value to `series(database)`, then
copy its `series_code` values into the observation function for that same database
and frequency. Source codes omit the database prefix.
