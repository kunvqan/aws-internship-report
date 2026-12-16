---
title: "Week 2 Worklog"
date: 2026-10-09
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Master AWS VPC networking fundamentals: CIDR blocks, Public vs. Private Subnets, Internet Gateways, Route Tables, Security Groups, and Network ACLs.
* Design and build multi-AZ custom VPC topologies in `us-east-1` for isolated Linux and Windows workloads.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Study IPv4 CIDR planning and subnetting on AWS (5 reserved IPs per subnet) <br> - Compare stateful Security Groups vs. stateless Network ACLs | 10/05/2026 | 10/05/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - **Practice:** Create custom VPC **`Linux-vpc`** (`10.0.0.0/16`) in `us-east-1` with 2 Public Subnets (`10.0.0.0/20`, `10.0.16.0/20`) and 2 Private Subnets (`10.0.128.0/20`, `10.0.144.0/20`) across `us-east-1a` and `us-east-1b` | 10/06/2026 | 10/06/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - **Practice:** Create custom VPC **`Windows-vpc`** (`10.0.0.0/16`) with matching 2 Public + 2 Private Subnets across 2 Availability Zones | 10/07/2026 | 10/07/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Attach Internet Gateways, configure public/private Route Tables, and define `Linux-SG` and `Windows-SG` inbound/outbound rules | 10/08/2026 | 10/08/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Verify network reachability between public and private tiers and document VPC architecture diagrams | 10/09/2026 | 10/09/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 2 Achievements:

* Built two production-style multi-AZ VPCs (`Linux-vpc` and `Windows-vpc`) in `us-east-1` totaling 14 subnets and 9 route tables alongside the default VPC.
* Gained hands-on confidence configuring Internet Gateways, route propagation, and least-privilege Security Groups (`Linux-SG`, `Windows-SG`).

![Custom Multi-AZ VPCs (Linux-vpc & Windows-vpc) in us-east-1](/images/aws-evidence/vpc-us-east-1.png)
