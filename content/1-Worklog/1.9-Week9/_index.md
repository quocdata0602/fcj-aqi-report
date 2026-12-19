---
title: "Week 9 Worklog"
date: 2026-12-04
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Establish the joint implementation plan for the whole team, lock in individual task assignments and handoff milestones, and begin implementation.
* Set up the Git repository structure, inspect historical OpenAQ/Open-Meteo metadata, and design the Gold Star Schema (5 Dim + 3 Fact).
* Read official AWS documentation in parallel with implementation to select the right services, configure properly, and prevent cost overruns.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Hold joint team planning meeting, finalize detailed task breakdown across 4 tracks (Member 1–4), align on S3 boundaries, `ap-southeast-2` region, and handoff milestones.<br>- Initialize the 4-folder structure in the shared repository (`00-infrastructure` to `04-analytics-ops`), create branch `feat/04-analytics-ops`, and configure `.gitignore` to block heavy data files (`*.csv.gz`, `*.parquet`). | 30/11/2026 | 30/11/2026 | <https://git-scm.com/docs> |
| 3 | - Begin assigned implementation: inspect metadata of 34 OpenAQ stations in Vietnam (`stations_vn.json`), confirming historical scope focuses on Hanoi and Ho Chi Minh City while Da Nang, Hai Phong, and Can Tho follow the hourly AQICN pipeline.<br>- Read official AWS documentation on Parquet format, Partition Projection, and service Free Tier limits to avoid misconfigurations causing unexpected charges. | 01/12/2026 | 01/12/2026 | <https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html> |
| 4 | - Design the detailed Gold Star Schema (5 Dim + 3 Fact) in `GOLD_STAR_SCHEMA.md`:<br>&emsp;+ 5 shared dimension tables: `dim_city`, `dim_date`, `dim_time_slot`, `dim_aqi_category` (aligned with 6 US EPA 2024+ tiers), `dim_station`.<br>&emsp;+ 3 fact tables separated by exact granularity: `fact_history_pm25_weather`, `fact_history_pm_daily_aqi`, `fact_daily_city_summary`. | 02/12/2026 | 02/12/2026 | <https://docs.aws.amazon.com/athena/latest/ug/ctas.html> |
| 5 | - Write SQL scripts for source table declarations (`01_create_tables.sql`) and CTAS statements writing physical Parquet to `s3://.../gold/star_schema/` (`02_build_gold_star_schema.sql`), separated from Member 2's `gold/city_daily_summary/`.<br>- Cross-check AWS pricing docs (DynamoDB, S3 Lifecycle, CloudWatch, Budgets) and verify 2 AWS Budgets on the team account (`Gioi-han-20-USD`, `My Monthly Cost Budget`) to monitor costs closely from day one. | 03/12/2026 | 03/12/2026 | <https://aws.amazon.com/pricing/> |
| 6 | - Author the CloudWatch Dashboard JSON configuration (`cloudwatch-dashboard.json`) with 9 panels covering all 4 Lambda functions, SQS/DLQ Alarms, SNS, REST API Gateway, and DynamoDB.<br>- Study lessons on Data Ingestion, Parquet, and storage optimization in the Data Engineering on AWS Learning Plan. | 04/12/2026 | 04/12/2026 | <https://skillbuilder.aws/learn> |

### Week 9 Achievements:

* Completed joint planning, clear task allocation for all 4 members, and began synchronized development on `feat/01..04` branches.
* Finalized the Gold Star Schema design (5 Dim tables, 3 Fact tables) along with all Athena SQL scripts and CloudWatch Dashboard JSON.
* Proactively reviewed official AWS documentation before deployment, ensuring proper service selection, lean configuration, and cost control from the start.
