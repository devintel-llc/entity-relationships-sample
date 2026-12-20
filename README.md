# Entity Relationships Sample: 100 Places Linked to Brand, Owner, Parent and Ticker

Free sample of [DevIntel Entity Relationships](https://devintel.io/entity-relationships): 100 places (stores, restaurants,
banks, fuel stations, hotels and other businesses) linked to the companies behind them: the brand each
place trades under, the legal entity operating it, its direct parent, its ultimate parent with LEI and
country, and where that company is listed, its ticker, exchange and SEC CIK. 41 brands,
40 tickers and 23 countries are in the sample.

The full dataset links about 5.1 million places in 227 countries to 4,876 brands and 2,588 listed
tickers, one row per place, and joins to [DevIntel POI Data](https://devintel.io/poi-data) on
`entity_id`.

## How the rows were chosen

80 rows are 2 places of each of 40 large brands, picked at random within each brand. 20 rows
are places whose operating company was found from exact identifiers (link_confidence `high`), such as
franchisees and local companies, to show the operator and parent columns.

Fill rates below are for the **full dataset**, not this sample.

## File

[`data/entity_relationships_sample.csv`](data/entity_relationships_sample.csv): UTF-8 CSV with a header row, 100 rows, 24 columns.
An empty cell means no value was found.

## Columns

| Column | Description | Filled (full dataset) |
|---|---|---:|
| `entity_id` | POI Data place id; joins to POI Data | 100.0% |
| `entity_name` | Place name, as in POI Data | 100.0% |
| `entity_type` | Place category, as in POI Data | 99.4% |
| `status` | Active or Inactive, as in POI Data | 100.0% |
| `city` | City, as in POI Data | 92.8% |
| `state` | State or region, as in POI Data | 100.0% |
| `iso_country_code` | Country (ISO 3166-1 alpha-3), as in POI Data | 100.0% |
| `brand_id` | Id of the brand the place trades under, the same on every place of that brand | 90.7% |
| `brand_name` | Brand name | 89.9% |
| `operator_lei` | LEI of the legal entity registered at this place (for a franchise, the franchisee), where it has one | 10.1% |
| `operator_name` | Legal name of the entity that operates this place | 11.4% |
| `operator_country` | Legal jurisdiction country of the operator (ISO 3166-1 alpha-2) | 10.1% |
| `parent_name` | Direct parent: the brand's owner, or the operator's direct accounting parent | 39.3% |
| `parent_lei` | LEI of the direct parent, where known | 24.7% |
| `ultimate_parent_name` | Top of the ownership chain (for a franchise, the brand's owner) | 99.7% |
| `ultimate_parent_lei` | LEI of the ultimate parent, where known | 54.6% |
| `ultimate_parent_country` | Legal jurisdiction country of the ultimate parent (ISO 3166-1 alpha-2), where known | 54.8% |
| `listed_company` | Nearest company in the chain listed on a stock exchange | 44.8% |
| `ticker` | Ticker of the listed company | 44.2% |
| `exchange` | Exchange of the listed company | 44.8% |
| `cik` | SEC CIK of the listed company, where it files with the SEC | 25.9% |
| `brand_link` | How the brand was found: brand_id (record carries the brand id), brand_name (record carries a brand name, matched in the country) or place_name (place name is a name the brand's places use in the country) | 90.7% |
| `operator_link` | How the operator was found: register_number, company_record, legal_name, franchise_record (named as the brand's franchisee at this address) or provider_record (enrolled care provider at this address) | 11.4% |
| `link_confidence` | high: exact ids only; medium: at least one name match | 100.0% |

The same descriptions are in [`schema.json`](schema.json) and [`datapackage.json`](datapackage.json).

## Quick start

```python
import pandas as pd

df = pd.read_csv("data/entity_relationships_sample.csv", dtype=str)
# Which listed companies own the most places in the sample?
df.groupby(["ticker", "listed_company"]).size().sort_values(ascending=False).head(20)
```

```sql
-- DuckDB: brands per ultimate parent
SELECT ultimate_parent_name, count(DISTINCT brand_name) AS brands, count(*) AS places
FROM read_csv('data/entity_relationships_sample.csv')
GROUP BY ALL ORDER BY places DESC LIMIT 20;
```

## Get the full data

The full table is sold by quote: see [Entity Relationships](https://devintel.io/entity-relationships) for what it contains and the
[data shop](https://shop.devintel.io/datasets/entity-relationships) to request it. Questions and custom extracts: info@devintel.io.

## Licence and attribution

This sample is provided by DevIntel (Devintel LLC) for evaluating Entity Relationships, under the
[DevIntel Data License](https://devintel.io/data-license). [`LICENSE.txt`](LICENSE.txt) holds the
data notice and the attribution that the open data in it requires; keep it with the file.
Company and brand names belong to their owners.

## Citation

DevIntel. *Entity Relationships*, December 2026 release. Free sample of 100 rows. https://devintel.io/entity-relationships
