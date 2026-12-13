# Dublin Airbnb Market Intelligence - Data Engineering & Analysis

A data engineering pipeline that ingests, cleans, and transforms raw, unstructured short-term
rental data into an optimized, star schema data warehouse powered by DuckDB.

## Operational Architecture

This project's architecture rejects flat-file processing in favor of a relational star schema.
Descriptive attributes sit in dimension tables and daily availability and reviews sit in fact
tables, all built in one batch with `CREATE TABLE ... AS SELECT`. The keys shown below are
logical: no primary key, foreign key or index constraints are declared in DuckDB.

### Data Warehouse Schema Blueprint

* **dim_listings** (6,966 rows): Core structural property parameters — accommodates, bedrooms, and pricing baselines.
* **dim_hosts** (4,058 rows): Host metadata tracking identity-verification status and superhost distribution.
* **dim_geography** (6,741 rows): Deduplicated spatial dimension using composite coordinate keys derived from latitude/longitude.
* **fact_occupancy** (2,548,066 rows): Forward-looking temporal event log capturing daily availability and night-stay constraints.
* **fact_reviews** (368,429 rows): Historical guest review log linking comment text and review metadata to listings.

```mermaid
erDiagram
    dim_hosts ||--o{ dim_listings : "host_id"
    dim_geography ||--o{ dim_listings : "geography_key"
    dim_listings ||--o{ fact_occupancy : "listing_key"
    dim_listings ||--o{ fact_reviews : "listing_key"

    dim_hosts {
        BIGINT host_id PK
        VARCHAR host_name
        VARCHAR host_location
        VARCHAR host_is_superhost
    }
    dim_geography {
        VARCHAR geography_key PK
        DOUBLE latitude
        DOUBLE longitude
        VARCHAR neighborhood
    }
    dim_listings {
        BIGINT listing_key PK
        BIGINT host_id FK
        VARCHAR geography_key FK
        VARCHAR room_type
        DOUBLE price
    }
    fact_occupancy {
        BIGINT listing_key FK
        TIMESTAMP date
        BOOLEAN is_available
        BIGINT minimum_nights
        BIGINT maximum_nights
    }
    fact_reviews {
        BIGINT review_key PK
        BIGINT listing_key FK
        TIMESTAMP date
        VARCHAR comments
    }
```

---

## Data Engineering & Cleaning Rules

The raw data contained structural anomalies, missing values, and mismatched data types. The
pipeline applies defensive sanitization using pandas:

1. **Text-based null traps:** Neutralized 127 text null traps across free-text fields — 32 in
   `reviews.comments` and 95 in `listings.description` (cast to empty string) to prevent
   downstream text-processing failures.
2. **Regex currency casts:** Stripped currency symbols and thousands separators from the raw
   `price` field via regex and cast the result to a numeric float (`$93.33` → `93.33`).
3. **Median imputation:** Filled missing values in `bathrooms`, `bedrooms`, `beds`, and `price`
   using the overall column median (not grouped by property or room type — a straightforward,
   single-pass imputation). Only 5,578 of 6,966 listings have a price, so about 1,388 prices
   (20%) are the median, 182.62.
4. **Boolean & datetime standardization:** Mapped calendar availability text flags (`'t'`/`'f'`)
   to true boolean values, and cast string date fields to explicit `datetime` types.

---

## Storage Engine & Performance

The warehouse is built on DuckDB (v1.5.4):

* **Column-oriented architecture:** reduces query I/O by scanning only the columns a query
  requests, rather than reading full rows from disk.
* **Compression:** the full warehouse — 2,934,260 total rows across all five tables — compresses
  into a single 99.01 MB local database file (`notebooks/dublin_airbnb.duckdb`).

---

## Repository Structure

```
.
├── data/                        # Raw Inside Airbnb source files (not committed — see Data Setup)
│   ├── listings.csv             # Summary listings
│   ├── listings.csv.gz          # Detailed listings
│   ├── calendar.csv.gz          # Daily availability
│   ├── reviews.csv              # Review summary
│   ├── reviews.csv.gz           # Detailed reviews
│   ├── neighbourhoods.csv       # Neighbourhood reference list
│   └── neighbourhoods.geojson   # Neighbourhood boundary polygons
├── notebooks/
│   ├── Data_Discovery.ipynb     # Dataset familiarization & profiling
│   ├── Data_Engineering.ipynb   # Ingestion, cleaning, star-schema modeling
│   └── dublin_airbnb.duckdb     # Output: DuckDB warehouse (generated locally, gitignored)
└── README.md
```

## Data Setup

Raw data is not committed to this repository. To reproduce:

1. Go to the [Inside Airbnb "Get the Data" page](https://insideairbnb.com/get-the-data/) and
   locate **Dublin, Ireland**.
2. Download into `data/`: `listings.csv.gz`, `listings.csv`,`calendar.csv.gz`, `reviews.csv.gz`,
   `reviews.csv`,`neighbourhoods.csv`, `neighbourhoods.geojson`.
No API keys or credentials are required.

## Environment Setup

```bash
# 1. Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 2. Install dependencies
pip install pandas numpy duckdb jupyter

# 3. Launch Jupyter
jupyter notebook notebooks/
```

## Run and Recreate the Warehouse

The database binary is excluded from source control (`.gitignore`) to prevent repository bloat.
To build and initialize the data warehouse locally:

1. Clone the repository:
   ```bash
   git clone https://github.com/viduracc/airbnb-analytics-pipeline.git
   cd airbnb-analytics-pipeline
   ```
2. Place the raw CSV/GeoJSON files from Data Setup into `data/`.
3. Execute the notebooks sequentially:
   - Run `notebooks/Data_Discovery.ipynb` to view the diagnostic/profiling audit.
   - Run `notebooks/Data_Engineering.ipynb` to execute the cleaning pipeline and build the
     DuckDB warehouse.

## Known Limitations & Next Steps

- No automated/scheduled pipeline — re-running against a new Inside Airbnb snapshot currently
  means manually re-executing both notebooks.
- No analytical SQL query set or EDA/statistical analysis has been built on top of the warehouse
  yet — the current scope is the engineering foundation (ingestion → cleaning → star schema),
  not market-level analysis.

## License & Data Attribution

Source data © [Inside Airbnb](https://insideairbnb.com/), licensed under a
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
This repository contains no raw Airbnb data and no database file, only the notebooks, and credits Inside Airbnb as the source per the license's attribution requirement.
