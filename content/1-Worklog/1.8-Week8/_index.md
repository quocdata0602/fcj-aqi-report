---
title: "Week 8 Worklog"
date: 2026-11-27
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Align with the team on the capstone project topic, data scope, and clear task allocation for all 4 members.
* Draft the overall Serverless Data Lakehouse architecture and Project Proposal.
* Start the Data Engineering on AWS Learning Plan (includes labs) on AWS Skill Builder.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Hold team ideation meeting and finalize the topic: Serverless Urban Air Quality (AQI) & Weather Data Lakehouse monitoring 5 major cities in Vietnam (Hanoi, Ho Chi Minh City, Da Nang, Hai Phong, Can Tho).<br>- Define 2 distinct user personas: citizens viewing the latest 24h metrics via Web and analysts/managers exploring multi-year history via BI Dashboards. | 23/11/2026 | 23/11/2026 | <https://hcm-rules.awsfcaj.com/> |
| 3 | - Survey real-world data sources:<br>&emsp;+ Historical 2024–2026 data from OpenAQ (µg/m³ concentrations) and historical weather from Open-Meteo.<br>&emsp;+ Hourly near-real-time data from AQICN API and Open-Meteo Forecast.<br>- Study the first course in the Data Engineering on AWS Learning Plan (Modern Data Architecture on AWS). | 24/11/2026 | 24/11/2026 | <https://skillbuilder.aws/learn> |
| 4 | - Assign 4 implementation tracks to 4 members:<br>&emsp;+ Member 1 (Hai): Infrastructure & Data Ingestion (Raw Bronze).<br>&emsp;+ Member 2 (Bao): Data Cleansing, Data Quality Gate & Daily Aggregation (ETL / DQ / Silver–Gold).<br>&emsp;+ Member 3 (Hoang): Hot Storage DynamoDB, REST API & Public CloudFront Web.<br>&emsp;+ Member 4 (Quoc — self): Gold Layer Analytics (Athena + Gold Star Schema), QuickSight BI Dashboards, CloudWatch Monitoring, Architecture & Cost Estimation. | 25/11/2026 | 25/11/2026 | <https://docs.aws.amazon.com/whitepapers/latest/build-modern-data-streaming-analytics-architectures/> |
| 5 | - Standardize the shared deployment region Asia Pacific (Sydney) — `ap-southeast-2`, S3 Medallion folder conventions (`bronze/`, `silver/`, `gold/`, `reports/`), and agree to omit Machine Learning to focus deeply on data engineering rigor. | 26/11/2026 | 26/11/2026 | <https://docs.aws.amazon.com/prescriptive-guidance/latest/modern-data-centric-use-cases/> |
| 6 | - Draft the Proposal, sketch the End-to-End data flow diagram, and complete lessons + labs on S3 Data Lakes in the Data Engineering on AWS Learning Plan. | 27/11/2026 | 27/11/2026 | <https://skillbuilder.aws/learn> |

### Week 8 Achievements:

* Finalized the project topic, 4-stage Medallion architecture in `ap-southeast-2`, and ownership boundaries across 4 members.
* Completed the Proposal draft with a clear problem statement, real data sources, and separation between hot serving (DynamoDB) and cold analytics (S3/Athena/QuickSight).
* Started the Data Engineering on AWS Learning Plan and mastered Data Lake design principles on S3.
