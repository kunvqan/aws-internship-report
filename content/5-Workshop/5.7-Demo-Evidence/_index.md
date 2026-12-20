---
title: "Demo & AWS Console Evidence"
date: 2026-12-16
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

#### Demo Video

Watch the full end-to-end demo of **S3 Data Lifecycle Advisor with Amazon Bedrock** running on AWS:

- **YouTube Demo Link:** <https://www.youtube.com/watch?v=9Z3VbvDi7l0>

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1rem 0;">
  <iframe src="https://www.youtube.com/embed/9Z3VbvDi7l0" title="S3 Data Lifecycle Advisor with Amazon Bedrock - Demo" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" allowfullscreen></iframe>
</div>

#### Run all six scenarios

```powershell
python scripts/run_demo_scenarios.py --profile tv5
```

| # | Scenario | Result on AWS |
|---|---|---|
| 1 | Eligible candidate under `reports/old/` | `RECOMMEND` STANDARD_IA |
| 2 | Small object (4 KB, below 128 KiB) | `REJECT` |
| 3 | Object Lock / Legal Hold (`archive/legal.zip`) | `ESCALATE` |
| 4 | Lifecycle conflict (Standard-IA at 30 days vs Glacier at 10 days) | `ESCALATE` with `TRANSITION_CONFLICT` |
| 5 | Inventory older than 48 hours | `STALE` → stale report |
| 6 | Production safety and email | Source bucket unchanged, no lifecycle rule written, SNS delivered |

#### AWS Console evidence

Step Functions execution graph, `RECOMMEND` branch:

![RECOMMEND graph](/images/5-Workshop/5.7-Demo-Evidence/part3-sfn-recommend-graph.jpg)

Step Functions execution graph, `ESCALATE` and `STALE` branches:

![ESCALATE and STALE graph](/images/5-Workshop/5.7-Demo-Evidence/part3-sfn-escalate-stale-graph.jpg)

Report written to the Report bucket under `reports/<scan_id>/`:

![Report bucket](/images/5-Workshop/5.7-Demo-Evidence/part3-s3-report-bucket.jpg)

Email received from Amazon SNS (risk and `Approval: REQUIRED`):

![SNS email](/images/5-Workshop/5.7-Demo-Evidence/part3-sns-email-received.jpg)

CloudWatch Logs of the Bedrock Advisor Lambda:

![Bedrock logs](/images/5-Workshop/5.7-Demo-Evidence/part3-cloudwatch-bedrock-logs.jpg)

CloudWatch dashboard `S3DataLifecycleAdvisor` after the demo run (5 scans started and succeeded, 1 stale inventory, 11 recommendations generated):

![CloudWatch dashboard](/images/5-Workshop/5.7-Demo-Evidence/cloudwatch-dashboard.png)

#### Proof that nothing is deleted

After the run the script checks that the source bucket still holds exactly the same objects and still has no lifecycle configuration. The advisor writes only under `ReportBucket/reports/`.
