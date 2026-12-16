---
title: "Week 11 Worklog"
date: 2026-12-11
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Implement and unit-test my Backend / Rule Engine module for **S3 Data Lifecycle Advisor** (`normalize_evidence`, `evaluate_rules`, `decision_policy.py`, `lifecycle_merge.py`) and write **Workshop Part 2**.
* Deploy and operate a real production web application server (`adspbooking-prod`) on Amazon EC2 in `ap-southeast-1` with an Elastic IP.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - **Practice:** Launch production EC2 instance **`adspbooking-prod`** (`t3.small`, `ap-southeast-1a`, key pair `adspbooking`) with a dedicated **Elastic IP** and scoped Security Group | 12/07/2026 | 12/07/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Implement **Deterministic Rule Engine** (`domain/decision_policy.py`, `policies/`) enforcing the `128 KiB` threshold, min storage durations, Object Lock/Legal Hold escalation, and noncurrent version / multipart upload checks | 12/08/2026 | 12/08/2026 | [Workshop Part 2](../../5-workshop/5.4-part2-rule-engine/) |
| 3 | - Implement **Lifecycle Merge/Diff** (`domain/lifecycle_merge.py`) to detect `TRANSITION_CONFLICT` safely without overwriting existing rules, plus Lambda handlers `normalize_evidence` and `evaluate_rules` | 12/09/2026 | 12/09/2026 | [Workshop Part 2](../../5-workshop/5.4-part2-rule-engine/) |
| 4 | - Write and run comprehensive `pytest` / `unittest` suites covering edge cases (4 KB objects, Object Lock, conflicting lifecycle rules, prompt-injection redaction) and test both Lambda functions on AWS Console | 12/10/2026 | 12/10/2026 | [Workshop Part 2](../../5-workshop/5.4-part2-rule-engine/) |
| 5 | - Author bilingual **Workshop Part 2 – Rule Engine & Lifecycle Policy Gate** (`EN/VI`) with packaging steps, test events, and Lambda execution screenshots | 12/11/2026 | 12/11/2026 | [Workshop Part 2](../../5-workshop/5.4-part2-rule-engine/) |

### Week 11 Achievements:

* Delivered the complete Deterministic Rule Engine, Lifecycle Merge/Diff logic, two tested AWS Lambda functions (`normalize_evidence`, `evaluate_rules`), and bilingual Workshop Part 2 for Team `5ChangLinhNguLam`.
* Deployed and verified `adspbooking-prod` (`t3.small` with Elastic IP) in `ap-southeast-1`.

![Running EC2 Instances (adspbooking-prod & discuss-backend) in ap-southeast-1](/images/aws-evidence/ec2-instances-sg.png)
