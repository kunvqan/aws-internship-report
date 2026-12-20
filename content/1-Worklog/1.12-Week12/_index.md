---
title: "Week 12 Worklog"
date: 2026-12-18
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Integrate and verify the end-to-end 6-scenario AWS Step Functions & Amazon Bedrock workflow with Team `5ChangLinhNguLam`, confirming zero source-bucket mutations and clean CloudWatch observability.
* Conduct a Well-Architected & cost review across my AWS account, finalize the bilingual Hugo internship report, and deploy it automatically via GitHub Pages.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Integrate TV2 Analytics outputs with the Rule Engine (`normalize_evidence`, `evaluate_rules`), Amazon Bedrock Advisor, Step Functions, and SNS notifications; verify automated Aurora snapshot & AWS Budgets status | 12/14/2026 | 12/14/2026 | [Demo Evidence](../../5-workshop/5.7-demo-evidence/) |
| 2 | - Review AWS Well-Architected Framework 6 Pillars (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability) against our project and lab architectures | 12/15/2026 | 12/15/2026 | <https://aws.amazon.com/architecture/well-architected/> |
| 3 | - Verify all **6 end-to-end demo scenarios** (`RECOMMEND`, `REJECT`, `ESCALATE`, `TRANSITION_CONFLICT`, `STALE`, and production safety), review CloudWatch Dashboard metrics, and validate `scripts/cleanup.py` dry-run | 12/16/2026 | 12/16/2026 | [Workshop Clean-up](../../5-workshop/5.9-cleanup/) |
| 4 | - Compile all 7 report sections (Worklog, Proposal, Blogs, Event Summary, Workshop, Self-Assessment, Feedback) in English & Vietnamese using Hugo (`hugo-theme-learn`) | 12/17/2026 | 12/17/2026 | <https://gohugo.io/documentation/> |
| 5 | - Configure GitHub Actions CI/CD workflow (`.github/workflows/hugo.yml`), deploy the site to GitHub Pages, verify all links & screenshots, and submit the final internship report <br> - **Event:** Attend *The Software Factory: What It Means for the Next Generation* at Bitexco Financial Tower (12/19/2026) | 12/18/2026 | 12/19/2026 | [Event 2](../../4-eventparticipated/4.2-event2/) |

### Week 12 Achievements:

* Verified end-to-end execution of all 6 demo scenarios for *S3 Data Lifecycle Advisor with Amazon Bedrock* with zero destructive mutations on the source bucket and full CloudWatch observability.
* Completed and published the full bilingual (English/Vietnamese) AWS Internship Report on GitHub Pages via automated Hugo GitHub Actions deployment.
