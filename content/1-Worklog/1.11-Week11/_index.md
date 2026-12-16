---
title: "Week 11 Worklog"
date: 2026-12-11
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Build and deploy the **Data & Analytics (`AnalyticsStack`)** layer for **S3 Data Lifecycle Advisor**: AWS Glue Data Catalog, Amazon Athena Workgroup, 5 SQL analytical queries, 4 input Lambda functions, unit tests, and bilingual **Workshop Part 1**.
* Deploy and operate a real production web application server (`adspbooking-prod`) on Amazon EC2 in `ap-southeast-1` with an Elastic IP.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - **Practice:** Launch production EC2 instance **`adspbooking-prod`** (`t3.small`, `ap-southeast-1a`, key pair `adspbooking`) with a dedicated **Elastic IP** and scoped Security Group | 12/07/2026 | 12/07/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Implement CDK **`AnalyticsStack`**: Glue database `s3_lifecycle_advisor` with 3 external tables (`object_inventory_csv`, `object_inventory_parquet`, `storage_class_analysis_csv`) and Athena Workgroup `s3-lifecycle-advisor-workgroup` (`SSE_S3`) | 12/08/2026 | 12/08/2026 | [Workshop Part 1](../../5-workshop/5.3-part1-data-analytics/) |
| 3 | - Write and test the 5 explicit-column Athena SQL queries (`create_inventory_table.sql`, `storage_by_class.sql`, `old_objects.sql`, `noncurrent_versions.sql`, `access_summary.sql`) in Amazon Athena Console | 12/09/2026 | 12/09/2026 | [Workshop Part 1](../../5-workshop/5.3-part1-data-analytics/) |
| 4 | - Implement and test the **4 input Lambda functions** (`validate-input`, `check-freshness`, `read-lifecycle-config`, `run-athena-queries`) and run unit tests (`tests/unit/test_tv2_data_analytics.py`) | 12/10/2026 | 12/10/2026 | [Workshop Part 1](../../5-workshop/5.3-part1-data-analytics/) |
| 5 | - Author bilingual **Workshop Part 1 – S3 Inventory, Glue & Athena** (`EN/VI`) with AWS Console screenshots (`part1-*.png`) and contribute to **Blog #1** | 12/11/2026 | 12/11/2026 | [Workshop Part 1](../../5-workshop/5.3-part1-data-analytics/) |

### Week 11 Achievements:

* Delivered the complete Data & Analytics pipeline (`AnalyticsStack`, Glue Data Catalog, Athena Workgroup, 5 SQL queries, 4 input Lambdas, unit tests, and bilingual Workshop Part 1) for Team `5ChangLinhNguLam`.
* Deployed and verified `adspbooking-prod` (`t3.small` with Elastic IP) in `ap-southeast-1`.

![Running EC2 Instances (adspbooking-prod & discuss-backend) in ap-southeast-1](/images/aws-evidence/ec2-instances-sg.png)
