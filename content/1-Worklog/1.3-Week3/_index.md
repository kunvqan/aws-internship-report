---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Launch, connect, and manage Amazon EC2 instances using SSH and AWS Systems Manager Session Manager.
* Understand EBS volume types, snapshots, AMIs, and Elastic IP.
* Build a High Availability architecture using Application Load Balancer (ALB) and Auto Scaling Group (ASG).

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Learn Amazon EC2 fundamentals: Instance families, AMI, Key Pairs, User Data <br> - **Practice:** Launch an EC2 instance in a Public Subnet and connect via SSH | 10/12/2026 | 10/12/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Learn EBS volume types (gp3, io2), Snapshots, and Elastic IP <br> - **Practice:** Attach an extra EBS volume, mount it in Linux, and create an AMI | 10/13/2026 | 10/13/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Learn AWS Systems Manager (Session Manager) for keyless access to Private EC2 <br> - **Practice:** Connect to an EC2 instance in a Private Subnet without Bastion Host | 10/14/2026 | 10/14/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Learn Elastic Load Balancing (ALB, NLB) & Target Groups <br> - **Practice:** Deploy a sample web app behind an Application Load Balancer | 10/15/2026 | 10/15/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Learn Auto Scaling Groups (Launch Templates, Scaling Policies) <br> - **Practice:** Configure ASG with ALB and run stress test to verify scale-out | 10/16/2026 | 10/16/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 3 Achievements:

* Confidently launched EC2 instances, managed EBS volumes/snapshots, and created custom AMIs.
* Accessed EC2 instances in private subnets securely without opening port 22 using SSM Session Manager.
* Deployed a fault-tolerant web tier combining Application Load Balancer and Auto Scaling Group.
