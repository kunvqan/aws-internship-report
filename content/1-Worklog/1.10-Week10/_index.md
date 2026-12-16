---
title: "Week 10 Worklog"
date: 2026-12-05
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Kick off and finalize our team (`5ChangLinhNguLam`) Proposal: **S3 Data Lifecycle Advisor with Amazon Bedrock** (`us-east-1`), locking down the 4 JSON Schemas and Rule Engine specifications.
* Attend the offline **AWS re:Invent Watch and Build Party** community event and practice AI-assisted cloud development (Kiro / AI-DLC).

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Collaborate with Team `5ChangLinhNguLam` to finalize the **Proposal** (*S3 Data Lifecycle Advisor with Amazon Bedrock*) covering 4 security boundaries (Read-Only Source, Analytics, Orchestration & AI, Human Approval) | 11/30/2026 | 11/30/2026 | [Proposal](../../2-proposal/) |
| 2 | - Align on the 4 canonical JSON Schemas (`scan-input.json`, `evidence-bundle.json`, `advisor-output.json`, `recommendation.json`) and design the **Deterministic Rule Engine** requirements (`>= 128 KiB`, min storage durations 30/90/180d, Object Lock/Legal Hold escalation) | 12/01/2026 | 12/01/2026 | [Proposal](../../2-proposal/) |
| 3 | - Review AWS Pricing Calculator estimates (`$0.56/month` for ~100 scans) and plan my Backend/Rule Engine deliverables (`normalize_evidence`, `evaluate_rules`, `lifecycle_merge`) | 12/02/2026 | 12/02/2026 | [Proposal](../../2-proposal/) |
| 4 | - Study Amazon Bedrock Converse API, anti-prompt-injection boundaries, and prepare AWS Free Tier tooling ahead of the weekend mini-hackathon | 12/03/2026 | 12/04/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - **Event:** Attend **AWS re:Invent Watch and Build Party** at Bitexco Tower (26th Floor, HCMC); learn Kiro, Kiro CLI, Harness/MCP, and participate in the 50-credit team mini-hackathon | 12/05/2026 | 12/05/2026 | [Event 1](../../4-eventparticipated/4.1-event1/) |

### Week 10 Achievements:

* Finalized the team's Proposal for *S3 Data Lifecycle Advisor with Amazon Bedrock* and locked down my Backend / Rule Engine architecture and JSON contracts.
* Participated in the **AWS re:Invent Watch and Build Party** mini-hackathon, gaining practical experience with human-in-the-loop AI-DLC workflows and resource-constrained prototyping on AWS.
