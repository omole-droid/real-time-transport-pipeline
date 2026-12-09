# Real-Time Public Transport Data Pipeline

An end-to-end ETL pipeline that ingests live GTFS-Realtime TripUpdates data from
Ireland's National Transport Authority (NTA), stores it in Postgres, and computes
punctuality KPIs for public transport stops across Ireland.

Built as part of an MSc Data Analytics module at Dublin Business School.

## What it does

- Polls the [NTA GTFS-Realtime v2 API](https://developer.nationaltransport.ie/) for live
  `TripUpdates` (arrival delay data for buses/trains/trams across Ireland)
- Enriches raw stop IDs with human-readable stop names using the NTA's static GTFS schedule
- Loads data through a staging → raw/history → view pipeline in Postgres, with a rolling
  7-day retention policy to keep the database lean
- Computes punctuality KPIs (on-time defined as arrival delay ≤ 0 seconds, per NTA convention),
  with a minimum 40-sample threshold before a stop's KPI is considered stable
- Includes unit tests (delay-to-minutes conversion, row-extraction shape) and an
  end-to-end integration test
- Runs a final live demo segment that ingests a real batch and reports sample KPIs

In test runs this pipeline ingested upwards of 2.9 million trip-update rows, with roughly
80% carrying a usable delay value for KPI calculation.

## Why it's built this way

- **Fair use of a public API**: polling interval and retry/backoff logic are deliberately
  conservative so as not to hammer a free government data source.
- **Staging tables are truncated between runs**: the API returns a full snapshot each call,
  not a diff, so staging only ever needs to hold the current batch before it's merged into
  history.
- **7-day retention**: this was built against a free-tier Neon Postgres instance with limited
  storage, so older raw rows are pruned on a schedule rather than kept forever.

## Tech stack

Python · Pandas · SQLAlchemy · PostgreSQL (tested on [Neon](https://neon.tech)) · Matplotlib

## Running it yourself

```bash
pip install -r requirements.txt
cp .env.example .env   # then fill in your own TFI_API_KEY and DB_URL
jupyter notebook Real_Time_Public_Transport_Data_Pipeline.ipynb
```

You'll need:
- A free API key from the [NTA developer portal](https://developer.nationaltransport.ie/)
- A Postgres database (a free [Neon](https://neon.tech) instance works well)

## AI assistance disclosure

Parts of this pipeline's code structure were developed with ChatGPT assistance for logic
integration in specific segments (noted inline in the notebook markdown/comments); all
validation, testing, and final implementation were done manually. This is consistent with
how I work generally — I use AI tools to speed up boilerplate and structuring, while owning
the design decisions, testing, and correctness checks myself.

## Notes

This was originally built and run in Google Colab; this repo version swaps the Colab-specific
file path for a local `data/` folder so it runs anywhere.
