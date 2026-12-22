# 🎬 Streaming Competitive Benchmark

Strategic catalog benchmarking across major streaming markets.

This project analyzes how major streaming platforms differentiate their content catalogs across scale, recency, international reach, genre strategy, quality and competitive overlap.

**Platforms analyzed:** Netflix · Amazon Prime Video · Disney Plus · Apple TV Plus · Paramount Plus

**Markets analyzed:** DE · ES · FR · GB · IT · KR · US

---

## 🔹 Data Source

All title-level metadata used in this project is sourced from the TMDB (The Movie Database) API.

Data includes:
- Title metadata (movie / TV)
- Release year
- Genres
- Origin country
- Language
- Popularity
- Vote average
- Vote count

The dataset is collected programmatically via the TMDB API under its terms of service.

Official website: https://www.themoviedb.org/  
API documentation: https://developer.themoviedb.org/

> *This product uses the TMDB API but is not endorsed or certified by TMDB.*
>
> *Streaming availability data (watch providers) is provided by JustWatch, via the TMDB API.*

TMDB and JustWatch attributions are separate requirements: TMDB for the title metadata, JustWatch for the provider availability data.

Raw API responses are stored locally and not redistributed in this repository.
The versioned `data/mart/` files are the analytical marts. `provider_catalog_mart.parquet` holds one row per provider, market, media type and title (TMDB metadata and provider availability); the other two marts are aggregates. See the License section.

---

## 🔗 Live Dashboard

👉 **[View Interactive Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiMDVhNGNjNWQtYTc2YS00YmI0LTk2NzctMTcwNWU5OGM0MmM0IiwidCI6IjgwNjZmMmRlLTgxZDctNGVjNC04Y2E5LTgzNzVjOTA4NjViNSJ9)**

Full dashboard documentation: 📄 [`dashboard/README.md`](dashboard/README.md)

---

## 📊 Project Architecture

```
Streaming_Benchmark_Project/
│
├── notebooks/
│   ├── README.md                         # Pipeline documentation
│   ├── 01_ingestion.ipynb                # TMDB API data collection
│   ├── 02_cleaning.ipynb                 # Normalization & deduplication
│   └── 03_build_mart.ipynb               # Analytical mart construction
│
├── data/
│   ├── raw/                              # Raw API responses (gitignored)
│   ├── clean/                            # Normalized data (gitignored)
│   └── mart/
│       ├── manifest.json
│       ├── provider_catalog_mart.parquet
│       ├── provider_market_metrics.parquet
│       └── overlap_matrix.parquet
│
├── dashboard/
│   ├── screenshots/                      # Dashboard page exports
│   └── README.md                         # Dashboard documentation
│
├── CHANGELOG.md
└── README.md
```

---

## 📓 Notebooks

Three-stage pipeline: collection → cleaning → mart build.

Full documentation: 📄 [`notebooks/README.md`](notebooks/README.md)

### `01_ingestion.ipynb` — Data Collection
Queries the TMDB API across a 5 providers × 7 markets grid. Handles pagination and rate limiting. Exports raw data to Parquet.

### `02_cleaning.ipynb` — Data Preparation
Normalizes schema, deduplicates titles by `(tmdb_id, media_type)`, maps provider IDs to canonical names, standardizes country codes and assigns recency buckets.

### `03_build_mart.ipynb` — Analytical Mart
Builds three tables at different analytical grains: title-level, provider × market, and provider-pair. See [`notebooks/README.md`](notebooks/README.md) for full column documentation.

---

## 🔎 Key Figures

Snapshot of 21 February 2026, all covered markets.

| Provider | Catalog entries | Unique titles | Non-local % | Local % | Unknown origin % | US-origin % of unique titles | Recent % (market average) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Netflix | 60,908 | 14,503 | 88.5 | 11.3 | 0.3 | 31.5 | 49.1 |
| Amazon Prime Video | 35,994 | 26,781 | 72.0 | 26.8 | 1.2 | 49.0 | 26.6 |
| Disney Plus | 23,290 | 5,850 | 84.5 | 15.0 | 0.5 | 58.6 | 33.7 |
| Paramount Plus | 3,666 | 2,564 | 49.0 | 49.6 | 1.4 | 72.4 | 33.0 |
| Apple TV Plus | 2,170 | 326 | 86.1 | 13.9 | 0.0 | 70.6 | 79.3 |
| **All providers** | **126,028** | **46,973** | **81.8** | **17.5** | **0.6** | **46.2** | **48.6** |

- Netflix has the most catalog entries; Amazon Prime Video has the most unique titles.
- Netflix has the highest non-local share, followed by Apple TV Plus and Disney Plus. Paramount Plus is the lowest.
- Apple TV Plus has the smallest catalog, the highest recent share and the highest recency intensity.
- Catalog overlap between competing providers is low: mean Jaccard 0.0070, median 0.0014.

Percentages are rounded and may not add up to exactly 100.

---

## 📈 KPI Definitions

### Counting units

| Unit | Meaning |
|---|---|
| **Catalog entry** | One `(canonical_provider, country, media_type, tmdb_id)` row. A title available from two providers or in two markets counts more than once |
| **Unique title** | One distinct `(media_type, tmdb_id)` within the current filter |
| **Market average** | Simple mean of the provider × market values in `provider_market_metrics` |
| **Provider average** | Simple mean of the five provider values (cards labelled "avg"). It differs from the pooled total: non-local is 76.0% as a provider average and 81.8% pooled |

### Measures

| KPI | Definition | Unit |
|---|---|---|
| **Catalog Entries** | Number of catalog entries | Entry |
| **Local Content %** | Entries whose origin country equals the market / all entries | Entry |
| **Non-Local Content %** | Entries with a known origin different from the market / all entries. "International Exposure" is the same measure | Entry |
| **Unknown Origin %** | Entries without origin country / all entries. Local + Non-local + Unknown = 100% | Entry |
| **US Content %** | Unique titles with US origin / unique titles. It answers a different question from Local Content % and is not comparable with it | Unique title |
| **`localization_index`** (mart column) | Local share among entries with a **known** origin, per provider × market. Equals `Local % / (1 - Unknown %)`. Not shown in the dashboard | Entry |
| **Recent Content %** | Entries released from 2021 onwards / entries, averaged across markets | Market average |
| **Recency Intensity** | Vote-count-weighted mean of Recent = 3, Mid = 2, Legacy = 1, averaged across markets | Market average |
| **Genre Concentration** | Herfindahl index of `primary_genre` shares, averaged across markets | Market average |
| **Intl Diversification** | Non-local share among known origins × `log1p(origin countries) / log1p(100)`, averaged across markets | Market average |
| **Weighted Rating** | Vote-count-weighted TMDB `vote_average` per provider × market, averaged across markets. Not validated as a quality score | Market average |
| **Jaccard Similarity** | Shared / total unique titles for two providers in one market, keys `(media_type, tmdb_id)`, self-pairs excluded | Provider pair × market |

Recency buckets for the 2026 snapshot: **Recent** 2021 or later, **Mid** 2012 to 2020, **Legacy** 2011 or earlier.

---

## 📸 Dashboard Preview

### Executive Overview
![Executive Overview](dashboard/screenshots/overview.png)

### Overlap & Exclusivity
![Overlap & Exclusivity](dashboard/screenshots/overlap.png)

For the full dashboard breakdown and documentation → 👉 [`dashboard/README.md`](dashboard/README.md)

---

## 🛠️ Tech Stack

| Tool | Usage |
|---|---|
| Python 3 | Data pipeline |
| `requests` | TMDB API calls |
| `pandas` | Data transformation |
| `pyarrow` | Parquet I/O |
| Power BI Desktop | Dashboard & visualization |
| DAX | Analytical measures |

---

## ⚙️ Setup

```bash
git clone https://github.com/matteocavo/Streaming_Competitive_Benchmark
cd Streaming_Competitive_Benchmark
python -m pip install requests pandas numpy pyarrow jupyter
export TMDB_API_KEY="your_api_key_here"
```

`pyarrow` reads and writes the Parquet marts. No versions are pinned because the
repository has no tested lockfile.

The versioned marts in `data/mart/` can be read directly, without a TMDB key. To rebuild them, run the notebooks in order — see [`notebooks/README.md`](notebooks/README.md). A new collection reflects TMDB availability on that date, so figures will differ from the snapshot documented here.

The Power BI file (`.pbix`) is not distributed in this repository; see [`dashboard/README.md`](dashboard/README.md#-data-loading).

---

## ⚠️ Dataset Limitations

| Limitation | Impact |
|---|---|
| **TMDB catalog coverage** | TMDB reflects reported availability, not contractual licensing. Some titles may be missing or misclassified by provider |
| **Partial market coverage** | Amazon Prime Video data available only for DE, GB, US — TMDB does not map flatrate availability for IT, FR, ES, KR. Paramount Plus available only for US, GB, FR |
| **Watch provider API constraints** | TMDB `/watch/providers` endpoint returns current availability — historical catalog changes are not captured |
| **Popularity bias** | `popularity` score is TMDB-internal and recency-weighted. Older titles are systematically underscored regardless of cultural relevance |
| **Vote coverage and rating weights** | `weighted_rating` is `sum(vote_average × vote_count) / sum(vote_count)` per provider × market. Entries with `vote_count = 0` (8,611 of 126,028, 6.8%) carry zero weight. Heavily voted titles dominate the result (the top 1% of entries hold 12% to 38% of all votes depending on the provider). Treat provider rating comparisons as unvalidated |
| **Unknown origin and genre** | 779 entries have no origin country and 3,098 have no primary genre |
| **Multi-provider and multi-market totals** | Pooled percentages are computed on catalog entries, so a title available in several providers or markets weighs once per entry |
| **Static commentary** | Text boxes in the dashboard describe the unfiltered dataset; rankings can differ under a market filter |
| **Language normalization** | `original_language` reflects primary production language — multilingual co-productions are assigned a single code |

These limitations should be considered when interpreting the results. Figures describe reported TMDB availability on the snapshot date, not licensing or investment, and provider rating comparisons are unvalidated.

Changes from the previous release are listed in [`CHANGELOG.md`](CHANGELOG.md).

---

## 📄 License

Original code is licensed under the [MIT License](LICENSE). TMDB metadata remains
subject to TMDB's terms; the software license does not relicense source data.
Raw API responses are not redistributed. `data/mart/provider_catalog_mart.parquet` is
title-level: it holds TMDB metadata per title (ID, title, genres, ratings, popularity)
and the provider availability per market, sourced via JustWatch. The two smaller marts
are aggregates. All of these remain subject to TMDB's terms and JustWatch attribution;
the MIT License covers the original code, not the source data. Redistribution of the
title-level file is under review.

---

## Related work

[Streaming Metadata Analytics](https://github.com/matteocavo/streaming-metadata-analytics)
uses synthetic viewing data to demonstrate engagement KPIs; this project instead
benchmarks reported TMDB catalog availability. Neither dataset proves causal
content strategy effects.
*Matteo Cavo — 2026*
