---
layout: page
title: Delay Radar
description: A daily data pipeline that tracks departure delays at Jakarta (CGK) and Bali (DPS) airports.
importance: 3
category: data
permalink: /projects/delay-radar/
---

**Code:** [github.com/t-edrinalsebayang/delay-radar](https://github.com/t-edrinalsebayang/delay-radar)

Delay Radar collects live departure data for Soekarno–Hatta (CGK) and Ngurah Rai (DPS) airports from the Aviationstack API and turns it into tables that answer three questions: which airlines leave on time, at which hours delays build up, and how the two airports compare.

#### How it works

1. **Extract and load (Python).** A script calls the Aviationstack API once per airport and appends the raw flights, airports and airlines data to ClickHouse. Raw tables are never overwritten, so every run is kept.
2. **Transform (dbt).** Three silver models clean and deduplicate the raw data. Three gold models build the outputs: airline on-time performance, departure delays by hour, and airport departure performance. A flight counts as delayed when it leaves more than 15 minutes late.
3. **Orchestrate (Airflow).** A daily DAG runs the load step, retrying twice on failure, and then runs `dbt build`.

ClickHouse runs locally in Docker. The API key is read from a `.env` file that is not committed to the repository.

#### Limitations

- **Sampling.** Each request returns only the first 100 flights per airport, and only flights active at run time, so busier periods are under-sampled.
- **Quota.** The Aviationstack free tier allows a small number of requests per month, which limits how often the pipeline can run.
- **Time zones.** Hourly results are bucketed in Jakarta time (WIB), so DPS hours, which are in WITA, appear one hour early.
