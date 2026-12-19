---
title: "Week 11 Worklog"
date: 2026-12-16
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Standardize the `04-analytics-ops/` folder, perform a security audit (mask AWS Account ID, remove draft files), and push clean code to `feat/04-analytics-ops`.
* Polish the 2-sheet QuickSight Dashboard UI, finalize the draw.io architecture diagram, cross-check the latest AWS pricing docs in `ap-southeast-2` for cost control, and enter estimates into `calculator.aws`.
* Run 4-stage integration testing with the team and begin drafting the internship report (12-week Worklog, Part 4 Workshop docs) — before recording the demo video.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Clean up `feat/04-analytics-ops`: organize SQL scripts in order `01_create_tables.sql` → `02_build_gold_star_schema.sql` → `03_analytics_queries.sql`, add `README.md`, `quicksight/datasets.sql`, `quicksight/DASHBOARD_SPEC.md`.<br>- Security scan 8 files (zero leaked credentials/emails), mask Account ID as `<AWS_ACCOUNT_ID>`, and push to GitHub. | 14/12/2026 | 14/12/2026 | <https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html> |
| 3 | - Polish QuickSight Dashboard visuals: arrange filter bar in a single horizontal row, apply Top 10 stations on Sheet 1, round to 1 decimal place, synchronize 5-tier US EPA colors, and apply conditional formatting to the Scorecard on Sheet 2.<br>- Capture full AWS Console screenshots of Athena, S3 `gold/star_schema/`, 2 QuickSight sheets, CloudWatch, and AWS Budgets as evidence. | 15/12/2026 | 15/12/2026 | <https://docs.aws.amazon.com/quicksight/latest/user/working-with-visuals.html> |
| 4 | - Re-read the latest official AWS pricing documentation for `ap-southeast-2` (including DynamoDB On-Demand after the 50% price reduction and QuickSight/AWS Quick billing mechanics even during trial) to ensure zero cost overruns, then input figures into `calculator.aws` and export the estimate and share link.<br>- Finalize the draw.io architecture diagram using the latest AWS icon pack and export `.xml` + `.png`. | 16/12/2026 | 16/12/2026 | <https://calculator.aws/> |
| 5 | - Run end-to-end 4-stage integration testing with Hai, Bao, and Hoang (Ingestion → S3 Parquet & DynamoDB → SQS/SNS Data Quality Gate → CloudFront Web → Athena, QuickSight & CloudWatch) and prepare to merge `feat/01..04` into `dev`. | 17/12/2026 | 17/12/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/analytics-lens/> |
| 6 | - Begin writing the internship report following the FCAJ template: draft detailed 12-week Daily Worklog (bilingual VI/EN and `.docx`), edit Part 4 Workshop documentation, and outline the demo recording script for next week.<br>- Continue Data Security, Governance, and Labs in the Data Engineering on AWS Learning Plan. | 18/12/2026 | 18/12/2026 | <https://hcm-rules.awsfcaj.com/> |

### Week 11 Achievements:

* Finalized and pushed clean `04-analytics-ops/` source code with masked Account ID to GitHub with zero merge conflicts.
* Completed QuickSight Dashboard polish, draw.io architecture diagram, Sydney cost estimate on `calculator.aws`, and 4-stage integration testing.
* Completed the structure and main draft of the internship report (12-week Worklog and Part 4 Workshop documentation), ready for finalization, demo recording, and submission in the final week.
