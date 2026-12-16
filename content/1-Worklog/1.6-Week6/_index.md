---
title: "Week 6 Worklog"
date: 2026-11-06
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Understand AWS managed relational database options: Amazon RDS, Amazon Aurora Serverless v2, and Amazon Lightsail Managed Databases.
* Provision and test real managed databases across both `ap-southeast-1` (Lightsail MySQL) and `us-east-1` (Aurora PostgreSQL Serverless v2).

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Compare self-managed DB on EC2 vs. Amazon RDS Multi-AZ, Read Replicas, and Aurora Serverless v2 (ACU auto-scaling) | 11/02/2026 | 11/02/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - **Practice:** Provision **Amazon Lightsail Managed Database** (`Workshop-DB-Instance`, MySQL `8.4.11`, 40 GB SSD, tag `dbname -> dbWordPress`) in `ap-southeast-1a` | 11/03/2026 | 11/03/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - **Practice:** Deploy **Amazon Aurora PostgreSQL Serverless v2** regional cluster (`database-2`, engine `aurora-postgresql17`) with Writer instance `database-2-instance-1` in `us-east-1` | 11/04/2026 | 11/04/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Configure parameter/option groups, review automated backup snapshots, and test database connectivity & security group rules | 11/05/2026 | 11/05/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Compare cost profiles (Lightsail predictable monthly pricing vs. Aurora Serverless v2 pay-per-ACU-hour) and review DynamoDB NoSQL basics | 11/06/2026 | 11/06/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 6 Achievements:

* Provisioned and verified both a Lightsail Managed MySQL 8.4 database (`Workshop-DB-Instance`) in Singapore and an Aurora PostgreSQL Serverless v2 cluster (`database-2`) in N. Virginia.
* Understood practical trade-offs between Multi-AZ failover, Read Replicas, and Serverless v2 ACU scaling—directly supporting our team's RDS technical blog.

![Amazon Lightsail Managed MySQL Database (Workshop-DB-Instance)](/images/aws-evidence/lightsail-databases.png)

![Amazon Aurora PostgreSQL Serverless v2 Cluster (database-2) in us-east-1](/images/aws-evidence/rds-aurora-us-east-1.png)
