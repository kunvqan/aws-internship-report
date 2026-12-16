---
title: "Week 11 Worklog"
date: 2026-12-11
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Deploy and operate a real production web application server on Amazon EC2 in `ap-southeast-1` with a static Elastic IP and scoped Security Group rules.
* Execute and document our team's hands-on AWS Workshop (*Secure Hybrid Access to S3 using VPC Endpoints*).

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - **Practice:** Launch production EC2 instance **`adspbooking-prod`** (`t3.small`, `ap-southeast-1a`, key pair `adspbooking`) and allocate/associate a dedicated **Elastic IP** | 12/07/2026 | 12/07/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Configure Security Group (`launch-wizard-1`), deploy backend runtime, and verify stable external access & service uptime | 12/08/2026 | 12/08/2026 |  |
| 3 | - Collaborate with teammates on the **Team Workshop**: set up VPC Cloud & VPC On-Premise topology and test **S3 Gateway VPC Endpoint** | 12/09/2026 | 12/09/2026 | [Workshop](../../5-workshop/) |
| 4 | - Continue **Team Workshop**: configure **S3 Interface VPC Endpoint**, Route 53 Private DNS resolution, and verify **VPC Endpoint Policies** | 12/10/2026 | 12/10/2026 | [Workshop](../../5-workshop/) |
| 5 | - Complete Workshop cleanup verification and organize bilingual Markdown documentation + step-by-step screenshots | 12/11/2026 | 12/11/2026 | [Workshop](../../5-workshop/) |

### Week 11 Achievements:

* Successfully deployed and stabilized `adspbooking-prod` (`t3.small` with Elastic IP) in `ap-southeast-1` for real application traffic.
* Completed and documented the team's hybrid networking Workshop covering Gateway Endpoints, Interface Endpoints, DNS simulation, and S3 Endpoint Policies.

![Running EC2 Instances (adspbooking-prod & discuss-backend) in ap-southeast-1](/images/aws-evidence/ec2-instances-sg.png)
