---
title: "Week 4 Worklog"
date: 2026-10-23
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Master Amazon S3 storage classes, versioning, lifecycle rules, S3 Storage Lens, and Cross-Region Replication (CRR).
* Understand Content Delivery Networks using Amazon CloudFront with Origin Access Control (OAC) to serve private S3 content securely.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Study Amazon S3 durability (11 9s), storage tiers (Standard, IA, Intelligent-Tiering, Glacier), and Block Public Access best practices | 10/19/2026 | 10/19/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - **Practice:** Create S3 buckets (`aws-first-cloud-ai-journey-2808`), enable Versioning, and configure Bucket Policies & Lifecycle transitions | 10/20/2026 | 10/20/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - **Practice:** Set up **S3 Cross-Region Replication (CRR)** using dedicated IAM role `s3crr_role_for_aws-first-cloud-ai-journey-2808` and custom replication policy | 10/21/2026 | 10/21/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - **Practice:** Configure **Amazon CloudFront** with **Origin Access Control (OAC)** (`E1K4C5G0KPDYZ9`) so static assets are served globally over HTTPS while keeping S3 private | 10/22/2026 | 10/22/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Explore S3 Storage Lens (`default-account-dashboard`) for storage metrics and clean up temporary test buckets | 10/23/2026 | 10/23/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 4 Achievements:

* Implemented automated S3 Cross-Region Replication with scoped IAM permissions for disaster recovery and low-latency regional access.
* Configured CloudFront Origin Access Control (OAC) to eliminate direct public bucket exposure while accelerating static asset delivery.
