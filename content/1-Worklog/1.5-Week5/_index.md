---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Apply the Principle of Least Privilege using IAM Users, Groups, Roles, and JSON Policies.
* Protect sensitive data and credentials using AWS KMS and AWS Secrets Manager.
* Audit API activity with AWS CloudTrail and protect web applications using AWS WAF.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Deep dive into AWS IAM: Users, Groups, Roles, Identity-based vs Resource-based Policies <br> - **Practice:** Create IAM user groups and write custom least-privilege JSON policies | 10/26/2026 | 10/26/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Learn IAM Roles for EC2/Lambda & Cross-Account Access <br> - **Practice:** Attach an IAM Role to EC2 to access S3 without storing Access Keys | 10/27/2026 | 10/27/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Learn AWS KMS (Symmetric/Asymmetric keys, Envelope Encryption) & Secrets Manager <br> - **Practice:** Encrypt S3/EBS with a Customer Managed Key (CMK) and store DB secrets | 10/28/2026 | 10/28/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Learn AWS CloudTrail & AWS Config for auditing and compliance <br> - **Practice:** Enable CloudTrail and inspect API event history | 10/29/2026 | 10/29/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Learn AWS WAF, AWS Shield, and Amazon GuardDuty <br> - **Practice:** Create a Web ACL in AWS WAF to block SQL Injection / rate-limit requests on ALB | 10/30/2026 | 10/30/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 5 Achievements:

* Replaced hardcoded AWS credentials on EC2 with IAM Roles.
* Configured data encryption at rest using AWS KMS and automated secret management with Secrets Manager.
* Set up CloudTrail auditing and applied AWS WAF rules to protect web endpoints.
