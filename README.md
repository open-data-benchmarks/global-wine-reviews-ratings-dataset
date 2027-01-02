> **Upstream Provenance & License Notice**: Original author: **zackthoutt**; original source: https://www.kaggle.com/datasets/zynicide/wine-reviews; original license: **CC BY-NC-SA 4.0**. Processing by Open Data Benchmarks: converted source files into columnar ZSTD Parquet / UTF-8 CSV and added schema documentation. No ownership is claimed; the original upstream license governs all use and redistribution.

# Global Wine Reviews, Tasting Notes & Pricing Dataset (130K+ Reviews)

> 130,000+ wine reviews with countries, wineries, grape varieties, point scores, prices, and tasting notes — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-280,902-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`280,902` total rows, `29.3 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/global-wine-reviews-ratings-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `winemag-data-130k-v2.parquet` | 129,975 | 16.43 MB | [Download Parquet](https://github.com/open-data-benchmarks/global-wine-reviews-ratings-dat |
| `winemag-data_first150k.parquet` | 150,927 | 12.85 MB | [Download Parquet](https://github.com/open-data-benchmarks/global-wine-reviews-ratings-dat |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `winemag-data-130k-v2.parquet` | 129,975 | 16.43 MB | column00, country, description, designation, points |
| `winemag-data_first150k.parquet` | 150,927 | 12.85 MB | column00, country, description, designation, points |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/global-wine-reviews-ratings-dataset/releases/download/v2026.12/winemag-data-130k-v2.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("winemag-data-130k-v2.parquet")
```

## Schema Preview (`winemag-data-130k-v2.parquet`)

| Column | Parquet Type |
| --- | --- |
| `column00` | `VARCHAR` |
| `country` | `VARCHAR` |
| `description` | `VARCHAR` |
| `designation` | `VARCHAR` |
| `points` | `VARCHAR` |
| `price` | `VARCHAR` |
| `province` | `VARCHAR` |
| `region_1` | `VARCHAR` |
| `region_2` | `VARCHAR` |
| `taster_name` | `VARCHAR` |
| `taster_twitter_handle` | `VARCHAR` |
| `title` | `VARCHAR` |
| `variety` | `VARCHAR` |
| `winery` | `VARCHAR` |
| `column14` | `VARCHAR` |
| `column15` | `VARCHAR` |
| `column16` | `VARCHAR` |
| `column17` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-winerev-d&utm_source=github&utm_medium=dataset&utm_campaign=global-wine-reviews-ratings-dataset) for structured `ecommerce` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset zynicide/wine-reviews and original public platform records) and enriched with reproducible refresh tooling._
