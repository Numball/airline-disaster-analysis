# Flight Crash Data Warehouse

**A unified aviation accident data pipeline** that aggregates crash data from Aviation Safety Network and NTSB (2010-2025) into a PostgreSQL star-schema warehouse for analysis.

## What This Does

- **Scrapes** aviation accident data from ASN and NTSB APIs
- **Transforms** raw data into a normalized star-schema database
- **Provides** 15+ years of accident data ready for analysis
- **Enables** complex queries across dates, locations, aircraft, and operators

## Quick Stats

- **Coverage**: 2010-2025
- **Sources**: Aviation Safety Network, NTSB, CSV data
- **Database**: PostgreSQL with star-schema design
- **Pre-scraped data**: Included and ready to load

## Repository Structure

```
ASN_scraping/          # Web scraper for Aviation Safety Network
NTSB_scraping/         # API extractor for NTSB data
TL/                    # Transform & Load scripts + database schema
```

## Getting Started

### 1. Initialize Database

```bash
cd TL
psql -U postgres -h localhost -d postgres -f commands.sql
```

### 2. Load Data

```bash
python load_staging.py
```

### 3. Query

```sql
-- Accidents by year
SELECT DATE_PART('year', d.full_date) as year, COUNT(*) 
FROM fact_accidents fa
JOIN dim_date d ON fa.date_key = d.date_key
GROUP BY year ORDER BY year DESC;
```

## Data Sources

| Source | Coverage | Method | What It Provides |
|--------|----------|--------|------------------|
| **ASN** | 2010-2025 | Web scraping | Comprehensive accident summaries |
| **NTSB** | 2010-2025 | API | Official investigation reports |
| **CSV** | Various | Files | Supplementary data |

## Database Schema

**Star Schema Design**:
- **Fact Table**: `fact_accidents` (central accident records)
- **Dimensions**: `dim_date`, `dim_time`, `dim_location`, `dim_aircraft`, `dim_operator`
- **Staging**: Raw data tables for ETL processing

## Running the Scrapers

### ASN Scraper (Optional - Data Included)

```bash
cd ASN_scraping
python scraper.py
```

Features: Resume capability, proxy support, realistic delays

### NTSB Scraper

```bash
cd NTSB_scraping
python script.py
```

Extracts monthly case files from NTSB API

## Prerequisites

- PostgreSQL 12+
- Python 3.8+
- Dependencies: `pip install requests beautifulsoup4 curl-cffi psycopg2-binary lxml`

## Example Queries

**Top dangerous aircraft types:**
```sql
SELECT da.type_name, COUNT(*) as accidents, AVG(fa.fatalities_total) as avg_fatalities
FROM fact_accidents fa
JOIN dim_aircraft da ON fa.aircraft_key = da.aircraft_key
WHERE fa.fatalities_total > 0
GROUP BY da.type_name
ORDER BY accidents DESC LIMIT 10;
```

**Accidents by country (last 5 years):**
```sql
SELECT dl.country, COUNT(*) as accidents, SUM(fa.fatalities_total) as fatalities
FROM fact_accidents fa
JOIN dim_location dl ON fa.location_key = dl.location_key
JOIN dim_date d ON fa.date_key = d.date_key
WHERE DATE_PART('year', d.full_date) >= DATE_PART('year', CURRENT_DATE) - 5
GROUP BY dl.country
ORDER BY accidents DESC;
```

## Troubleshooting

**Database connection issues**: Use `127.0.0.1` instead of `localhost`  
**Scraper blocked**: Increase delays or use proxies (see `proxies.txt`)  
**Duplicate keys**: `TRUNCATE` staging tables and reload  
**Missing database**: `CREATE DATABASE FlightAccidentMain;`

## Architecture

```
Data Sources → Scrapers → JSON → Staging Tables → ETL → Star Schema → Analytics
```


---

**Last Updated**: December 2025 | **Data**: 2010-2025 | **Sources**: ASN, NTSB, CSV
