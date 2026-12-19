---
title: "Week 10 Worklog"
date: 2026-12-11
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Deploy 4 Athena source tables and 8 physical Gold Star Schema tables on AWS (`ap-southeast-2`) from Member 2's data handoff (including the full `/all/` update).
* Build and publish a complete 2-sheet Amazon QuickSight Dashboard with automated nightly Incremental Refresh at 00:45.
* Import CloudWatch Dashboard `urban-aqi-pj-dashboard` and continue Athena/QuickSight modules in the Data Engineering on AWS Learning Plan.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Receive Silver/Gold data handoff from Member 1 and Member 2; configure Athena query result location at `s3://.../athena-results/` and run `01_create_tables.sql`.<br>- Resolve real-world schema mismatch reading `gold_city_daily_summary` (`HIVE_BAD_DATA`: align `BIGINT` for `aqi_observation_count` and `DOUBLE` for `weather_observation_count`). | 07/12/2026 | 07/12/2026 | <https://docs.aws.amazon.com/athena/latest/ug/> |
| 3 | - Run `02_build_gold_star_schema.sql` to physically materialize 8 Parquet+Snappy tables under `gold/star_schema/`.<br>- Fix `timestamp(0)` incompatibility of `SEQUENCE` in `dim_date` on Athena v3 using `CAST(full_date AS DATE)`. | 08/12/2026 | 08/12/2026 | <https://docs.aws.amazon.com/athena/latest/ug/ctas.html> |
| 4 | - Import `cloudwatch-dashboard.json` to create `urban-aqi-pj-dashboard` (9 panels) and switch time axis to Vietnam Time (UTC+07:00).<br>- Connect Amazon QuickSight (AWS Quick) in `ap-southeast-2` to Athena & S3; create 3 SPICE datasets via Custom SQL (`Hourly PM2.5 and Weather`, `Daily EPA AQI Tiers`, `Daily 5 Cities AQI`). | 09/12/2026 | 09/12/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/> |
| 5 | - Build Sheet 1 (`Historical PM2.5 Analysis (2024–2026)`): shared filters + View By (`truncDate`) parameter, 4 synchronized KPI cards, Trendline with WHO (15) & US EPA (35.4) reference lines, 5-tier EPA color Donut, station ranking, wind speed and precipitation impact.<br>- Build Sheet 2 (`5-City Daily Air Quality Tracker`): Date and Region → City filters, 4 AQI-focused KPI cards, 5-city trend, Min/Avg/Max range, North–Central–South regional comparison, and conditionally formatted Scorecard table. | 10/12/2026 | 10/12/2026 | <https://docs.aws.amazon.com/quicksight/latest/user/> |
| 6 | - Configure Incremental Refresh (`Date` column, 3-day lookback window, daily schedule at 00:45 VN time) reading directly from `gold_city_daily_summary` with `CAST(g."date" AS DATE)` to run automatically through 2027.<br>- After Member 2 updated the full historical dataset `/all/` (commit `21d5669`), repoint `LOCATION` of 2 source tables to `/all/` (avoiding `part2/` duplication), rebuild 3 Gold tables (`dim_station = 41`, `fact_history_pm25_weather = 476,716`, `fact_history_pm_daily_aqi = 10,862`), refresh SPICE, and continue BI & Analytics in the Data Engineering on AWS Learning Plan. | 11/12/2026 | 11/12/2026 | <https://docs.aws.amazon.com/quicksight/latest/user/refreshing-imported-data.html> |

### Week 10 Achievements:

* Materialized all 8 physical Gold Star Schema tables on the full `/all/` dataset (31 Hanoi stations + 2 Ho Chi Minh City stations, 476,716 hourly PM2.5 records, 6,098 valid 24h PM2.5 station-days).
* Published the complete 2-sheet QuickSight Dashboard with automated 00:45 daily Incremental Refresh (continuously consulting official AWS docs on Athena v3, SPICE, and pricing to configure accurately without cost overruns).
* Activated CloudWatch Dashboard `urban-aqi-pj-dashboard` (9 panels in VN time), confirming zero errors across all 4 Lambda functions and `OK` status on the DLQ Alarm.
