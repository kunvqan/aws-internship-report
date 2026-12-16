---
title: "Event 3"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event Summary: "FCAJ x FPTU: Cloud Mastery"

### 1. General Information

* **Event Name:** FCAJ x FPTU: Cloud Mastery (Cloud Enterprise in Action / Cloud Mastery Workshop)
* **Organizers:** First Cloud AI Journey (FCJ / FCAJ) & FPT University (FPTU)
* **Format:** Offline (in-person workshop with interactive Q&A, live QR quizzes, and prize giveaways)
* **Date & Time:** December 12, 2026 | 09:00 – 12:00
* **Location:** 26th Floor, Bitexco Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City
* **Role:** Attendee

---

### 2. Event Objectives

* Equip FPT University students (OJT interns and AWS learners) with practical knowledge of **CloudOps** and enterprise AWS architecture at an intermediate-to-advanced level (300+ to 400).
* Help students recognize the gap between small university labs/projects and real-world enterprise environments (multi-team collaboration, banking compliance, automation, and fault-tolerant design).
* Build an engineering mindset and core technical vocabulary around safe deployments, automated operations, multi-account networking, and High Availability (HA).
* Foster peer interaction and reinforce key concepts through live quizzes and a collaborative "Boss Battle" minigame.

---

### 3. Speakers

* **Duy Khanh** – FCJ Admin (FCJ Team)
* **Phuc Khang** – Member of FCJ (FCAJ)
* **Le Tan Luc** – Cloud Native Engineer at LBC Corporation
* **Nguyen Van Duy Khiem** – DevOps Engineer at Style Solution
* **Do Hoang Hieu** – CloudOps Engineer

---

### 4. Key Highlights

#### Session 1: From Secure Code to Safe Release (Speaker: Duy Khanh)
* **CloudOps Overview:** Managing shared cloud infrastructure across multiple parallel development teams, covering cost control, Infrastructure as Code (IaC), access governance (AWS IAM, Service Control Policies, AWS Config), observability, and incident response.
* **Code Security with Snyk & Shift Left Security:** Shifting security checks earlier into development/CI to lower remediation costs. Demonstrated using **Snyk** to scan source code for vulnerabilities (SQL injection, prompt injection), check dependency CVEs with patch suggestions, and scan container base images and IaC templates.
* **Safe Deployment Strategies:** Highlighted risks of *Big Bang* deployments and compared **Rolling** (gradual replacement, slower rollback), **Blue-Green** (duplicate environment with fast traffic cutover/rollback), and **Canary** (releasing to a small percentage of users before expanding).
* **Safe Releases with LaunchDarkly:** Distinguished **Deploy** (pushing code to an environment) from **Release** (exposing features to users) using **Feature Flags** in LaunchDarkly for targeted rollouts and instant rollback.

#### Session 2: CloudOps Automation – Build, Break, Heal (Speaker: Phuc Khang)
* **Operating Model Shift:** Moving from manual ticket-driven operations (e.g., spending 150/200 hours/week provisioning environments for 50 developers) toward **Self-service**, **Self-healing**, and **Autonomous** operations.
* **Build (Standardize – Infrastructure as a Product):** Built an Internal Developer Platform with **Backstage** using "Golden Paths" (starter templates, Dockerfile, Terraform, GitHub Actions with OIDC instead of long-lived keys, pushing to **Amazon ECR** and running on **Amazon ECS Fargate** with IAM guardrails and mandatory tagging), paired with **Ephemeral Environments** per Pull Request.
* **Break (Prove – Chaos Engineering):** Applied the 4-step loop (*Steady State, Hypothesis, Inject Fault, Observe*) using **AWS Fault Injection Service (FIS)** and **Amazon CloudWatch** stop conditions to test blast-radius-controlled failures (e.g., stopping an ECS task).
* **Heal (Automate – Self-Healing Loop):** Implemented *Detect – Decide – Act – Verify* using **Amazon CloudWatch Alarms**, **Amazon EventBridge**, **AWS Step Functions**, and **AWS Lambda / SSM Automation** to roll back faulty ECS deployments automatically.
* **Agentic Ops:** Introduced 3 automation tiers: *Automation* (rule-based), *AIOps* (metric/log analysis & suggestions), and *Agentic Ops* (AI agents investigating iteratively with RAG-backed runbooks and proposing least-privilege actions for human approval).

#### Session 3: Multi-Account Networking on AWS for Banking (Speakers: Le Tan Luc & Nguyen Van Duy Khiem)
* **Account Isolation & VPC Fundamentals:** Separating AWS accounts by business domain (Mobile App, Payment, Fraud, Lending, Data) for compliance and blast-radius isolation; reviewed CIDR blocks (5 reserved IPs per subnet), Route Tables, Security Groups, and NACLs.
* **VPC Peering & AWS Nitro:** Direct private connectivity encrypted at the hardware layer via Nitro Card for VPC, noting limitations: no transitive routing, no overlapping CIDRs, and mesh complexity at scale (10 VPCs = 45 peering connections; 20 VPCs = 190).
* **AWS Transit Gateway & Hub-and-Spoke:** Centralized routing hub (up to 5,000 attachments) shared across the Organization via **AWS RAM**, supporting Dev/Prod isolation via Route Tables, centralized **Egress VPC** (NAT Gateway + Firewall), and on-premises connectivity via **AWS Site-to-Site VPN** or **AWS Direct Connect**.
* **Inspection VPC & Gateway Load Balancer:** Placing firewall appliances behind a **Gateway Load Balancer** in a dedicated Security Account with **Appliance Mode** enabled on Transit Gateway to prevent asymmetric routing drops across AZs.
* **Choosing by Scale:** VPC Peering is cost-effective for 2–3 VPCs; **AWS Transit Gateway** is preferred for 3+ VPCs, strict environment isolation, and hybrid connectivity.

#### Session 4: Enterprise High Availability (HA) (Speaker: Do Hoang Hieu)
* **Practical Multi-AZ Architecture:** Through the interactive *"Survive or Crash"* game across 4 scenarios, showed that "Multi-AZ on paper" still fails if single points of failure exist (e.g., a single NAT Gateway in a failed AZ) or if health checks are misconfigured.
* **Failure Modes & HA Metrics:** Covered instance failures, full AZ outages, and **gray failures** (service degraded while health checks still report healthy), alongside key metrics: **RTO**, **RPO**, **SLO**, and Availability calculation.
* **Static Stability & Control Plane vs. Data Plane:** Provisioning $N/(N-1)$ capacity upfront so remaining AZs absorb traffic immediately without relying on Control Plane provisioning during an outage.
* **Health Check Tuning & Testing:** Reviewed **ALB** and **Auto Scaling Group** defaults (30s interval, 300s grace period, deregistration delay, avoiding `401/403/404` as healthy matchers) and validation tools (**ARC Zonal Shift**, **AWS FIS**, **AWS Resilience Hub**).

#### Closing Activity: "Boss Battle" Quiz Minigame
* Attendees scanned a QR code to join an internal quiz platform, collaboratively answering review questions to defeat the boss, with AWS caps and sticker packs awarded to the top 5 scorers.

---

### 5. Key Takeaways & Practical Applications

1. **Adopt Shift Left Security & Separate Deploy from Release:** Integrate static/dependency/IaC scanning (e.g., Snyk) early in CI pipelines and prefer Blue-Green, Canary, or Feature Flags (LaunchDarkly) over risky Big Bang releases.
2. **Standardize Self-Service Infrastructure & Test Failures Proactively:** Use standardized IaC templates (Terraform, GitHub Actions OIDC, ECS Fargate) with strict IAM boundaries, and validate resilience with AWS FIS plus automated CloudWatch/EventBridge/Step Functions/Lambda remediation.
3. **Design Scalable Multi-Account Networking:** Avoid putting all workloads in one AWS account; adopt **AWS Transit Gateway** with **AWS RAM** and an **Inspection VPC** once scaling past 3+ VPCs or integrating on-premises networks.
4. **Engineer True High Availability:** Define RTO, RPO, and SLO upfront, eliminate single-AZ bottlenecks (such as a single NAT Gateway), plan for Static Stability ($N/(N-1)$), and tune ALB/ASG health checks properly.
5. **Follow Up on Advanced Keywords:** Because the sessions covered 300–400 level enterprise patterns, documenting key terms and practicing them hands-on afterward helps bridge classroom knowledge to production cloud work.

#### Event Photos

<!-- Add your event photo to static/images/4-EventParticipated/event3-checkin.jpg and uncomment the line below -->
<!-- ![Check-in at FCAJ x FPTU: Cloud Mastery](/images/4-EventParticipated/event3-checkin.jpg) -->
