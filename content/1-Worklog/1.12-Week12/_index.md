---
title: "Week 12 Worklog"
date: 2026-12-18
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Deploy an additional backend server (`discuss-backend`) managed via AWS Systems Manager (SSM) and verify automated database backups.
* Conduct a Well-Architected & cost review across my AWS account, finalize the bilingual Hugo internship report, and deploy it automatically via GitHub Pages.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Verify automated Aurora PostgreSQL Serverless v2 cluster snapshot (`rds:database-2-2026-12-14-08-34`) and review account Billing/Credits (`$161.19` remaining) | 12/14/2026 | 12/14/2026 |  |
| 2 | - Review AWS Well-Architected Framework 6 Pillars (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability) against my deployments | 12/15/2026 | 12/15/2026 | <https://aws.amazon.com/architecture/well-architected/> |
| 3 | - **Practice:** Launch **`discuss-backend`** (`t3.small`, `ap-southeast-1a`, Security Group `discuss-backend-sg`) and register it as an **AWS Systems Manager (SSM) Managed Instance** | 12/16/2026 | 12/16/2026 |  |
| 4 | - Compile all 7 report sections (Worklog, Proposal, Blogs, Event Summary, Workshop, Self-Assessment, Feedback) in English & Vietnamese using Hugo (`hugo-theme-learn`) | 12/17/2026 | 12/17/2026 |  |
| 5 | - Configure GitHub Actions CI/CD workflow (`.github/workflows/hugo.yml`), deploy the site to GitHub Pages, verify all links & screenshots, and submit the final report | 12/18/2026 | 12/18/2026 |  |

### Week 12 Achievements:

* Deployed `discuss-backend` with SSM management enabled and verified database snapshot integrity and AWS Budget tracking.
* Completed and published the full bilingual (English/Vietnamese) AWS Internship Report on GitHub Pages via automated Hugo GitHub Actions deployment.
