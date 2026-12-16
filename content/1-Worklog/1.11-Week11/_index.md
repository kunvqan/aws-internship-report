---
title: "Week 11 Worklog"
date: 2026-12-11
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Build and deploy the **Data & Analytics (`AnalyticsStack`)** layer for our team's capstone project **S3 Data Lifecycle Advisor with Amazon Bedrock** (`us-east-1`): AWS Glue Data Catalog, Amazon Athena Workgroup, 5 SQL analytical queries, and 4 input Lambda functions.
* Verify all data analytics components with automated unit tests (`pytest`) and write the bilingual **Workshop Part 1 – S3 Inventory, Glue & Athena**.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Upload demo objects and generated Parquet/CSV fixtures (`reports/old/`, `small/`, `archive/`, `logs/old/`) to `SourceBucket` and `InventoryBucket` with separated S3 prefixes | 12/07/2026 | 12/07/2026 | [Workshop Part 1](../../5-workshop/5.3-part1-data-analytics/) |
| 2 | - Implement and deploy CDK **`AnalyticsStack`**: AWS Glue database `s3_lifecycle_advisor` with 3 external tables (`object_inventory_csv`, `object_inventory_parquet`, `storage_class_analysis_csv`) and Amazon Athena Workgroup `s3-lifecycle-advisor-workgroup` (`SSE_S3`) | 12/08/2026 | 12/08/2026 | [Workshop Part 1](../../5-workshop/5.3-part1-data-analytics/) |
| 3 | - Write and execute the 5 explicit-column Athena SQL queries (`create_inventory_table.sql`, `storage_by_class.sql`, `old_objects.sql`, `noncurrent_versions.sql`, `access_summary.sql`) to inspect object age, size, noncurrent versions, and access evidence | 12/09/2026 | 12/09/2026 | [Workshop Part 1](../../5-workshop/5.3-part1-data-analytics/) |
| 4 | - Implement and validate the **4 input Lambda functions** (`validate-input`, `check-freshness`, `read-lifecycle-config`, `run-athena-queries`) via AWS CLI invoke and `pytest` (`tests/unit/test_tv2_data_analytics.py`) | 12/10/2026 | 12/10/2026 | [Workshop Part 1](../../5-workshop/5.3-part1-data-analytics/) |
| 5 | - Author bilingual **Workshop Part 1 – S3 Inventory, Glue & Athena** (`EN/VI`) with AWS Console screenshots (`part1-*.png`) and contribute to **Blog #1** | 12/11/2026 | 12/11/2026 | [Workshop Part 1](../../5-workshop/5.3-part1-data-analytics/) |

### Week 11 Achievements:

* Delivered the complete Data & Analytics pipeline (`AnalyticsStack`, Glue Data Catalog, Athena Workgroup, 5 SQL queries, 4 input Lambdas, and unit tests) for Team `5ChangLinhNguLam`.
* Completed and verified bilingual Workshop Part 1 with full AWS Console evidence showing Glue tables and Athena query results.

![AWS Glue Data Catalog Tables in s3_lifecycle_advisor](/images/5-Workshop/5.3-Part1-Data-Analytics/part1-glue-catalog-tables.png)

![Amazon Athena Query Results on Parquet Inventory](/images/5-Workshop/5.3-Part1-Data-Analytics/part1-athena-query-results.png)
