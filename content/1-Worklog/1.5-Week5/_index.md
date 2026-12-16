---
title: "Week 5 Worklog"
date: 2026-10-30
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Master AWS Identity and Access Management (IAM): Roles, Trust Relationships, Service-Linked Roles, and Customer-Managed Policies following least privilege.
* Explore encryption and secrets management using AWS KMS and AWS Secrets Manager.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Study IAM policy evaluation logic (Explicit Deny > Allow > Implicit Deny), JSON policy structure, and temporary credentials via AWS STS | 10/26/2026 | 10/26/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - **Practice:** Audit and configure IAM Roles across services (`Windows-instance`, `s3crr_role_for_aws-first-cloud-ai-journey-2808`, `http-function-url-tutorial-role`) and service-linked roles for RDS, Resource Explorer, Support, and Trusted Advisor | 10/27/2026 | 10/27/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - **Practice:** Create and scope Customer-Managed Policies (Lambda basic execution & S3 CRR scoped bucket actions) | 10/28/2026 | 10/28/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Study encryption at rest and in transit with **AWS KMS** (Customer Managed Keys vs. AWS Managed Keys) and **AWS Secrets Manager** for database credential rotation | 10/29/2026 | 10/29/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Run IAM Security Checkup (verify Root MFA active, zero Root access keys, no unused IAM users) | 10/30/2026 | 10/30/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 5 Achievements:

* Enforced least-privilege access across EC2, Lambda, and S3 replication workflows using dedicated IAM Roles and Customer-Managed Policies rather than long-lived user credentials.
* Verified account security posture and practiced KMS / Secrets Manager fundamentals for securing sensitive application configurations.

![IAM Roles Configured Across Services in AWS Account](/images/aws-evidence/iam-roles.png)
