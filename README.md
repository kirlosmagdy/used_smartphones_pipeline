# Used Smartphone Listings Scraper (Egypt)

A small data-collection prototype that scrapes used smartphone listings from two Egyptian marketplaces into CSV files. It was built as a Junior Data Engineer assessment.

> **Status: data-collection prototype.**
> The Kafka / Spark / Airflow / Snowflake architecture that used to be described in this README is **only a design proposal**. No code in this repository implements it. See [What is actually implemented](#what-is-actually-implemented) and [Design proposal (not implemented)](#design-proposal-not-implemented).

---

## What is actually implemented

| File | What it really is |
|---|---|
| `used_phones_data_pipeline.ipynb` | A Jupyter notebook with **two scraper cells**. Cell 1 scrapes MobileMasr with `requests` + BeautifulSoup. Cell 2 scrapes Noon with Selenium + BeautifulSoup. There are no cleaning, analysis, or pipeline cells. |
| `mobilemisr_phones.csv` | Output of the MobileMasr scraper: **480 listings** captured on 2025-10-15. |
| `noon_used_phones.csv` | Output of the Noon scraper: **15 listings** captured on 2025-10-15. |
| `the chrome driver/` | A Windows ChromeDriver bundled for the Selenium cell. |
| `Jr Data Engineer Assessment.pdf` | The assessment brief this work was produced for. |
| `architecture diagram.png` | The proposed production architecture — **a design drawing, not an implementation**. |

### What each scraper does

**MobileMasr** (`requests` + BeautifulSoup)
- Loops over search result pages 1–20 for `used mobile`.
- Reads the product card name, price, seller name and listing URL from CSS classes.
- Writes `mobilemisr_phones.csv` with columns `phone_name, Price, Seller_Name, Listing_URL, Scraped_Date`.

**Noon** (Selenium + BeautifulSoup)
- Opens Noon, searches for `used phones`, scrolls to load more products, then parses the page source.
- Writes `noon_used_phones.csv` with the same five columns.
- Note: the notebook stores the product **rating** in the `Seller_Name` column, and prices are text in EGP (for example `22,800 جنيه`).

### What is NOT implemented

There is no code in this repository for: Kafka, Spark, Airflow, dbt, Snowflake, a data warehouse, star-schema tables, data-quality tests, dashboards, an AI pricing engine, internal sales transactions, or user activity logs. Those appear only in the design below.

### Known limitations

- The scrapers write prices as free text with currency, so the CSVs are not analysis-ready.
- There is no de-duplication, validation, scheduling, or retry logic.
- Site selectors are brittle; both sites have likely changed since October 2025 and the scrapers may need selector updates.
- The notebook overwrites the CSV files every time it runs.

---

## How to run what exists

```bash
pip install jupyter requests beautifulsoup4 selenium pandas
jupyter notebook used_phones_data_pipeline.ipynb
```

Run the two scraper cells from top to bottom. The Noon cell opens a visible Chrome window and needs a Chrome/ChromeDriver version match; if the bundled driver does not match your Chrome, remove `the chrome driver/` from `PATH` and let Selenium Manager resolve a driver.

---

## Repository structure

```
used_smartphones_pipeline/
├── used_phones_data_pipeline.ipynb   # the two scrapers (the only code)
├── mobilemisr_phones.csv             # 480 MobileMasr listings, 2025-10-15
├── noon_used_phones.csv              # 15 Noon listings, 2025-10-15
├── architecture diagram.png          # design proposal only (not built)
├── Jr Data Engineer Assessment.pdf   # assessment brief
└── the chrome driver/                # bundled ChromeDriver (Windows)
```

---

## Design proposal (not implemented)

> Everything in this section is a **future design**, not a description of existing code. It is kept here as a roadmap for turning the prototype into a production pipeline.

The original design sketch (`architecture diagram.png`) proposes two paths into a central storage layer:

```
Scraped data ─┐
Internal sales ─┤
User activity ──┼──► Kafka (real-time) ──► Spark transformation ──► Storage ──► dbt + BI
AI pricing ─────┘                                                      ▲
Manual market data ──► Airflow ──► dbt transformation ─────────────────┘
```

### Proposed components

| Layer | Proposed technology | Role in the design |
|---|---|---|
| Ingestion | Apache Kafka | Receive real-time events from scrapers, app logs and the pricing engine |
| Processing | Apache Spark | Transform streaming events before storage |
| Orchestration | Apache Airflow | Schedule scraping, processing and dbt jobs |
| Transformation | dbt | Model and test analytics-ready tables |
| Storage | Snowflake | Central cloud data warehouse |
| Analytics | Power BI / Tableau | Dashboards for business users |

### Proposed warehouse schema (design only)

```
FACT: fact_used_phone_listings
- listing_id (UUID)
- date_id (FK), product_id (FK), source_id (FK), seller_id (FK), url_id (FK)
- price_amount, price_currency

DIM: dim_product      (product_id, brand, model, storage_gb)
DIM: dim_source       (source_id, source_domain, source_type)
DIM: dim_listing_url  (url_id, full_url)
DIM: dim_seller       (seller_id, seller_name)
DIM: dim_date         (date_id, scraped_date, ingestion_date)
```

### What building it would take

- [ ] Move the two scraper cells into Python modules with config-driven selectors and logging.
- [ ] Add a cleaning step: parse EGP prices to numbers, normalize phone names, de-duplicate listings.
- [ ] Wrap scraping and cleaning in an Airflow DAG (batch path) and publish to cloud storage.
- [ ] Add Kafka producers/consumers if true streaming is actually needed; the batch path alone already covers daily price tracking.
- [ ] Load into Snowflake, build the star schema above with dbt models and dbt tests.
- [ ] Add a BI dashboard and a price-tracking view over time.

Until those exist, treat this repository as a **scraping prototype plus a design document**, not as a data engineering pipeline.
