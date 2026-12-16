---
title: "Week 10 Worklog"
date: 2026-12-05
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Kick off and finalize our team (`5ChangLinhNguLam`) Proposal: **S3 Data Lifecycle Advisor with Amazon Bedrock** (`us-east-1`), taking ownership of **TV2 – Data & Analytics Engineer** (`fixtures/`, Glue Data Catalog, Athena Workgroup, SQL queries, and 4 input Lambdas).
* Attend the offline **AWS re:Invent Watch and Build Party** community event and practice AI-assisted cloud development (Kiro / AI-DLC).

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Collaborate with Team `5ChangLinhNguLam` to finalize the **Proposal** (*S3 Data Lifecycle Advisor with Amazon Bedrock*) covering 4 security boundaries (Read-Only Source, Analytics, Orchestration & AI, Human Approval) | 11/30/2026 | 11/30/2026 | [Proposal](../../2-proposal/) |
| 2 | - Design the **Data & Analytics (TV2)** contract: separate S3 Inventory metadata (`LastModifiedDate`) from S3 Storage Class Analysis access evidence (`retrieval_requests`, `retrieved_bytes`) | 12/01/2026 | 12/01/2026 | [Workshop Part 1](../../5-workshop/5.3-part1-data-analytics/) |
| 3 | - Build deterministic demo **fixtures** (`fixtures/inventory.csv`, `inventory.parquet`, `storage-class-analysis.csv`, `lifecycle-existing.json`, `lifecycle-conflict.json`) via `scripts/generate_fixtures.py` and `scripts/upload_demo_data.py` | 12/02/2026 | 12/03/2026 | [Workshop Part 1](../../5-workshop/5.3-part1-data-analytics/) |
| 4 | - Review AWS Pricing Calculator estimates (`$0.56/month` for ~100 scans, Parquet + Athena selective queries `$0.00`) and prepare AWS tooling ahead of the weekend mini-hackathon | 12/04/2026 | 12/04/2026 | [Proposal](../../2-proposal/) |
| 5 | - **Event:** Attend **AWS re:Invent Watch and Build Party** at Bitexco Tower (26th Floor, HCMC); learn Kiro, Kiro CLI, Harness/MCP, and participate in the 50-credit team mini-hackathon | 12/05/2026 | 12/05/2026 | [Event 1](../../4-eventparticipated/4.1-event1/) |

### Week 10 Achievements:

* Finalized the team's Proposal for *S3 Data Lifecycle Advisor with Amazon Bedrock* and delivered the `fixtures/` generation & S3 upload pipeline covering all demo scenarios.
* Participated in the **AWS re:Invent Watch and Build Party** mini-hackathon, gaining practical experience with human-in-the-loop AI-DLC workflows and resource-constrained prototyping on AWS.
