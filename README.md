# Natural Earth Populated Places: 7,342 cities worldwide

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/natural-earth-populated-places) ![Licence](https://img.shields.io/badge/licence-Public_domain-blue) ![Records](https://img.shields.io/badge/records-7%2C342-green)

Search 7,342 populated places from Natural Earth 1:10m (v5.1.2): names, country, admin region, coordinates, population estimates, capital and megacity flags, rank. Public domain. Embedded data, no scraping, pay per record.

## What you get
- **7,342 records**, each carrying its own `license` and `attribution` fields, ready to republish with the required credit.
- A **100-record free sample** in this repository: [`sample.jsonl`](sample.jsonl) and [`sample.csv`](sample.csv) (opens as a table on GitHub).
- The **full dataset** as a filterable API (JSON, CSV, Excel), no scraping, no login: [Natural Earth Populated Places: 7,342 cities worldwide on Apify](https://apify.com/phonic_lily/natural-earth-populated-places).

## One record
```json
{
  "ne_id": 1159112629,
  "name": "Colonia del Sacramento",
  "name_ascii": "Colonia del Sacramento",
  "name_alt": null,
  "feature_class": "Admin-1 capital",
  "country": "Uruguay",
  "country_iso_a2": "UY",
  "country_a3": "URY",
  "sovereign": "Uruguay",
  "admin1": "Colonia",
  "lat": -34.469788,
  "lon": -57.836116
}
```

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/natural-earth-populated-places').call(run_input={'maxResults': 10})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Or from the command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~natural-earth-populated-places/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d '{"maxResults": 10}'
```
Pricing is pay-per-record on Apify (see the Actor page); the sample here is free.

## Fields
| Field | Description |
|---|---|
| `ne_id` | Natural Earth feature identifier. |
| `name` | Place name. |
| `name_ascii` | Plain ASCII name. |
| `name_alt` | Alternate name, null if none. |
| `feature_class` | Natural Earth feature class. |
| `country` | Country name. |
| `country_iso_a2` | ISO 3166-1 alpha-2 code, null where Natural Earth has none. |
| `country_a3` | Natural Earth admin-0 A3 code. |
| `sovereign` | Sovereign state name. |
| `admin1` | Admin-1 region name. |
| `lat` | Latitude, decimal degrees. |
| `lon` | Longitude, decimal degrees. |
| `pop_max` | Maximum population estimate, null if unknown. |
| `pop_min` | Minimum population estimate, null if unknown. |
| `pop_other` | Other population estimate, null if unknown. |
| `is_country_capital` | True for a national capital. |
| `is_world_city` | Natural Earth world city flag. |
| `is_megacity` | Natural Earth megacity flag. |
| `rank_max` | Label rank from pop_max. |
| `rank_min` | Label rank from pop_min. |
| `scalerank` | Natural Earth scale rank. |
| `min_zoom` | Suggested minimum map zoom. |
| `note` | Natural Earth note, null if none. |

## Data, licence and attribution
Natural Earth ne_10m_populated_places_simple, GeoJSON from https://github.com/nvkelso/natural-earth-vector (tag v5.1.2). Terms of use (https://www.naturalearthdata.com/about/terms-of-use/): all Natural Earth vector and raster data are in the public domain, free for personal, educational and commercial use, crediting unnecessary. Source value -99, empty strings and population 0 (unknown in Natural Earth) are returned as null, never 0.

**Licence:** Public domain (Natural Earth)

**Attribution:** Made with Natural Earth. Free vector and raster map data @ naturalearthdata.com. Natural Earth data is in the public domain; crediting is optional.

Snapshot date: Natural Earth v5.1.2, prepared 2026-11. Empty values are `null`, never 0.

## Cite this dataset
GitHub's *Cite this repository* button reads [`CITATION.cff`](CITATION.cff).

## Feedback
Found an error or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/natural-earth-populated-places.html](https://adminglobalcostdata.github.io/datasets/natural-earth-populated-places.html).

Same theme:
- [GeoNames Cities 500+: 236,971 places worldwide](https://github.com/adminglobalcostdata/geonames-cities-500)
- [ROR Research Organizations: 146,716 institutions](https://github.com/adminglobalcostdata/ror-research-organizations)
- [OpenAlex Institutions: 143,455 universities and labs](https://github.com/adminglobalcostdata/openalex-institutions)
