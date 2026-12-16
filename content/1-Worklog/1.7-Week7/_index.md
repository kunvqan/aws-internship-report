---
title: "Week 7 Worklog"
date: 2026-11-13
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Deploy a full-stack CMS application on Amazon Lightsail connected to a managed MySQL database.
* Enable multi-region inventory tracking using AWS Resource Explorer and analyze monthly AWS Cost & Usage breakdowns.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - **Practice:** Launch **`Workshop-WordPress`** on Amazon Lightsail (`ap-southeast-1a`, 512 MB RAM, 2 vCPUs, 20 GB SSD) | 11/09/2026 | 11/09/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Connect `Workshop-WordPress` to `Workshop-DB-Instance` (MySQL 8.4) to decouple the web tier from the database tier | 11/10/2026 | 11/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - **Practice:** Enable **AWS Resource Explorer** across `ap-southeast-1` (42 indexed resources) and `us-east-1` / Global (116 indexed resources) for centralized multi-region search | 11/11/2026 | 11/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Review Billing & Cost Management reports (comparing Oct vs. Nov credit consumption across Lightsail, Aurora Serverless v2, and EBS snapshots) | 11/12/2026 | 11/12/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Stop idle `Workshop-WordPress` instance after testing and study CloudFormation / Infrastructure as Code fundamentals | 11/13/2026 | 11/13/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 7 Achievements:

* Decoupled and verified a WordPress web tier (`Workshop-WordPress`) running against a managed Lightsail MySQL database (`Workshop-DB-Instance`).
* Activated AWS Resource Explorer across regions so I can quickly audit every active VPC, EC2, RDS, and IAM resource before cleanup.

![Amazon Lightsail Instance (Workshop-WordPress) in ap-southeast-1](/images/aws-evidence/lightsail-instances.png)
