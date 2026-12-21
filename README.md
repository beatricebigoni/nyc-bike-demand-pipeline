# NYC Bike-Sharing Demand: a Multi-Source Data Pipeline

End-to-end data management pipeline that combines **Citi Bike trips**, **hourly weather** and
**New York Knicks home games** into one hourly dataset for demand analysis, stored in **SQLite**.

> MSc Data Science, University of Milano-Bicocca, *Data Management* course (January 2026).
> Team project by **Beatrice Bigoni**, Clelia Meloni and Luca Rossini.

## What it does

| Step | Source | How |
|---|---|---|
| Acquisition | Citi Bike trip history (53 monthly files, Nov 2024 to Oct 2025) | downloaded and read in chunks with pandas |
| | Hourly weather for New York | Open-Meteo REST API (`openmeteo-requests`, cached with `requests-cache`) |
| | Knicks game schedule | web scraping with Selenium and BeautifulSoup |
| Cleaning | all three | invalid trips filtered, trips aggregated by hour, time zones aligned, games labelled home/away |
| Integration | all three | shared hourly key `YYYYMMDDHH`, coverage checks, event window expansion around games |
| Target | integrated table | hourly demand classes built from quantiles of the number of trips |
| Storage | integrated table | SQLite database, then SQL queries on the stored data |

The result is one row per hour (8,760 hours) with trip counts, member/casual split, average duration,
weather variables and a game-day flag.

## Repository

```
nyc-bike-demand-pipeline/
├── nyc_bike_demand_pipeline.ipynb   # full pipeline with outputs
├── report/NYC_Mobility_Data_Pipeline.pdf   # slides
├── report/Project_Report.pdf               # full report
└── requirements.txt
```

## Run it

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook nyc_bike_demand_pipeline.ipynb
```

1. Download the monthly trip files from the [Citi Bike system data page](https://citibikenyc.com/system-data)
   (November 2024 to October 2025) and unzip them into `data/bike/`.
2. Weather is fetched from the Open-Meteo API at run time (no key needed).
3. Scraping needs Google Chrome; the notebook was run with a Selenium container, and a local Chrome driver works too.

Data are not included in this repository: Citi Bike data are distributed under the
[Citi Bike Data License Agreement](https://citibikenyc.com/data-sharing-policy).

## Skills shown

Python · pandas · REST APIs · web scraping (Selenium, BeautifulSoup) · data cleaning ·
data integration · SQLite / SQL · Docker
