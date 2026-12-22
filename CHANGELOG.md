# Changelog

## v1.0.1 — 2026-12-22

Corrective release. Same data snapshot (2026-02-21), no new collection.

### Fixed
- Decimal values were loaded as text and converted without a culture, so on non-US locales the decimal point was read as a thousands separator. All Power Query conversions now use `en-US`.
- Removed the compensating `/10000` from the Power BI measures that relied on it (Weighted Rating, Recent %, Recency Intensity, Recency Intensity (Metrics), Intl Diversification, Intl Diversification by Provider, Genre Concentration). Popularity values are read correctly.
- Removed duplicate Paramount Plus US rows created after provider name mapping: the catalog mart goes from 127,399 to 126,028 rows.
- Title keys now include `media_type`, so a movie and a TV series with the same TMDB ID are no longer merged.
- Each provider pair is stored once in the overlap matrix; self-pairs are excluded from overlap averages (mean Jaccard 0.0070).
- Local, Non-local and Unknown origin percentages share one grain (provider × market × media type × title) and add up to 100%.
- Corrected dashboard measures, labels, number formats and commentary, including a truncated provider name.

### Changed
Non-local % on the corrected marts, previous measure definition against the new one:

| Provider | Previous definition | v1.0.1 |
|---|---:|---:|
| Netflix | 82.2 | 88.5 |
| Apple TV Plus | 95.4 | 86.1 |
| Disney Plus | 79.8 | 84.5 |
| Amazon Prime Video | 78.1 | 72.0 |
| Paramount Plus | 47.5 | 49.0 |

The ranking changes: Netflix now has the highest non-local share.

### Documentation
- KPI definitions, counting units, recency buckets and limitations aligned with the implementation.
- Six dashboard screenshots regenerated.
- `.pbix` files and local working folders are excluded from version control.

## v1.0 — 2026-02-27
Initial public portfolio release (tag `V1.0.0`).
