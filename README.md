# Dublin Airbnb Analytics Infrastructure Pipeline

A data engineering pipeline that ingests, cleans, and transforms raw, unstructured short-term rental data into an optimized, high-performance Star Schema Data Warehouse powered by DuckDB.

## Operational Architecture

This project architecture rejects flat-file processing in favor of a relational Star Schema. Descriptive metadata is isolated into low-cardinality Dimension Tables, while transactional events are streamed into compressed, foreign-key-indexed Fact Tables.

Architectural Layout:
- dim_hosts and dim_geography filter into dim_listings.
- dim_listings connects directly to fact_occupancy and fact_reviews via unified surrogate keys.

### Data Warehouse Schema Blueprint
*   dim_listings (6,966 rows): Core structural property parameters including accommodates, bedrooms, and pricing baselines.
*   dim_hosts (4,058 rows): Verified operator metadata tracking host identity status and Superhost distributions.
*   dim_geography (6,741 rows): Deduplicated spatial dimension utilizing composite coordinate keys generated from latitude and longitude.
*   fact_occupancy (2,548,066 rows): High-volume forward-looking temporal event log capturing availability and booking parameters.
*   fact_reviews (368,429 rows): Historical consumer sentiment log linking text comments and review footprints to properties.

---

## Advanced Data Engineering and Cleaning Rules

The raw data contained structural anomalies, missing variables, and mismatched data types. The pipeline executes defensive sanitization using Pandas:

1.  Text-Based Null Traps: Neutralized over 32 hidden floating-point NaN value traps embedded within the text comment fields of reviews to prevent text-processing pipeline failures.
2.  Regular Expression Currency Casts: Developed robust regex cleaning rules to strip financial text patterns (currency symbols and commas), safely converting object data types into high-precision numeric floats.
3.  Statistical Median Imputation: Identified missing data gaps in property structural capacities and applied structural median value imputations grouped by property sub-types to maintain distribution integrity.
4.  Temporal and Flag Standardization: Transformed binary indicator fields ('t'/'f') into true boolean flags (True/False) and cast object strings into explicit datetime indices.

---

## Storage Engine and Performance Benchmarks

The warehouse is built on DuckDB (v1.5.4):
*   Column-Oriented Architecture: Reduces query IO overhead by only scanning columns requested by analytical queries rather than reading full rows from disk.
*   Advanced Compression: The entire production-ready warehouse encompassing 2,934,260 total database records compresses down into a single, high-density 99.01 MB local database binary file (dublin_airbnb.duckdb).
---

## Run and Recreate the Warehouse

The database binary is excluded from source control (.gitignore) to prevent repository bloat. To build and initialize the data warehouse locally:

1. Clone the repository:
   git clone https://github.com/viduracc/airbnb-analytics-pipeline.git
   cd airbnb-analytics-pipeline

2. Ensure the raw CSV dataset dependencies are placed in your local data directory. /data

3. Execute the notebooks sequentially:
   * Run notebooks/Data_Discovery.ipynb to view the diagnostic audit.
   * Run notebooks/Data_Engineering.ipynb to execute the cleaning pipeline and compile the physical DuckDB database.
