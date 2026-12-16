---
title: "Week 3 Worklog"
date: 2026-10-16
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Understand Amazon EC2 instance families, pricing models, Key Pairs, User Data bootstrapping, and EBS volume types (`gp3`).
* Practice launching Linux and Windows EC2 instances, attaching IAM Instance Profiles, and creating AMIs & EBS Snapshots for backup/recovery.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Study EC2 lifecycle, instance sizing (`t3` burstable family), and SSH/RDP connectivity via Key Pairs | 10/12/2026 | 10/12/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - **Practice:** Launch Linux and Windows EC2 instances inside `Linux-vpc` and `Windows-vpc` with custom Security Groups | 10/13/2026 | 10/13/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - **Practice:** Attach IAM Role & Instance Profile (`Windows-instance`) to grant AWS API permissions without hardcoded credentials | 10/14/2026 | 10/14/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - **Practice:** Create custom Amazon Machine Image (`ami-05d394913431d12cc`) and 30 GiB EBS Snapshots (`snap-0eabc8104dac7054e`, `snap-040a50345f625e84a`) to test backup & restore | 10/15/2026 | 10/15/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Review Elastic Load Balancing (ALB/NLB), Auto Scaling Group concepts, and terminate idle lab EC2 instances to save credits | 10/16/2026 | 10/16/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 3 Achievements:

* Successfully launched, connected to, and configured both Linux and Windows EC2 servers using IAM Instance Profiles instead of static access keys.
* Practiced creating custom AMIs and EBS Snapshots for rapid server recovery, while terminating unused instances to keep monthly costs minimal.

![EC2 EBS Snapshots & AMI Backup Artifacts in us-east-1](/images/aws-evidence/ec2-ebs-snapshots.png)
