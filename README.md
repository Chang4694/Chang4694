# Chandraprakash Choudhary — Staff Cloud Engineer
**AWS Solutions Architect – Professional** | **Azure Administrator Associate** | **6+ Years Production Cloud Ops**
[LinkedIn](https://www.linkedin.com/in/chandraprakash-c) · cchoudhary4694@gmail.com

> **Note on Confidentiality:** Production infrastructure codebases from my roles at enterprise SaaS and hardware organizations are proprietary under NDA. Below are sanitized architecture case study and a public Terraform reference blueprint demonstrating my IaC, SRE, and FinOps patterns.

---

## Core Architecture & Operational Impact

| Focus Area | Proven Production Outcomes |
|---|---|
| **IaC & Cloud Migration** | Migrated around 6+ enterprise SAP landscapes to AWS; cut on-prem operational costs by **50%** and deployment times by **75%** via Terraform. |
| **SRE & Disaster Recovery** | Architected AWS Elastic DR & Azure Site Recovery failover pipelines, reducing downtime by **95%** across mock and live DR drills. |
| **FinOps & COGS Reduction** | Reduced SaaS cloud spend via AWS Cost Explorer, AWS FinOps Agent, EC2/RDS Reserved Instances, Spot capacity, and DynamoDB tuning. |
| **Release & Observability** | Operated Blue-Green & Canary deployments with automated rollback; built telemetry across Coralogix, Prometheus, Grafana, and CloudWatch. |

---

## Sanitized Enterprise Architecture Case Studies

### 1. SaaS Cloud FinOps & Multi-AZ Container Platform (AWS ECS on EC2 + Terraform)
* **Context:** High-availability SaaS workloads requiring predictable COGS, dense container bin-packing, and zero-downtime releases.
* **Architecture:** Modular Terraform managing Multi-AZ VPCs, Amazon ECS on EC2 Auto Scaling Groups, Capacity Provider Managed Scaling, RDS, and DynamoDB, backed by Coralogix and CloudWatch Agent alerting.
* **FinOps Execution:** Audited cluster utilization with AWS Cost Explorer and AWS FinOps Agent; paired EC2/RDS Reserved Instances for baseline load with diversified Spot capacity for burst traffic, cleaned up idle resources and right-sizing compute, then locked in commitments and tuned storage and networking, and analyzed DynamoDB usage before committing.

* **Outcome:** Stabilized production availability while measurably lowering infrastructure COGS.

### 2. Zero-Downtime Blue-Green & Canary Release Pipeline (Consumer Networking Scale)
* **Context:** High-traffic production workloads across EC2, Auto Scaling, ECS, RDS, and Lambda requiring safe, high-frequency releases.
* **Architecture:** Automated CI/CD via GitHub Actions and Jenkins progressively shifting traffic across environments with post-deployment health checks and version verification.
* **Outcome:** Eliminated manual release errors and enforced automated rollbacks on degraded telemetry signals.

### 3. Enterprise Cloud Migration & Automated Disaster Recovery (6+ Clients)
* **Context:** Legacy on-premises SAP and enterprise landscapes needing cloud modernization, hybrid connectivity, and strict RTO/RPO compliance.
* **Architecture:** Hybrid networking via Direct Connect, Transit Gateway, PrivateLink, and FortiGate firewalls; OS hardening to CIS Benchmarks; automated provisioning via Terraform and failover via AWS Elastic DR.
* **Outcome:** **50%** lower operational cost, **75%** faster provisioning, **95%** downtime reduction, and **20+** AWS Well-Architected Reviews delivered.

---

## Public Reference Architecture
* **[aws-ecs-ec2-finops-blueprint](https://github.com/Chang4694/aws-ecs-ec2-finops-blueprint):** Modular Terraform + GitHub Actions CI blueprint for a Multi-AZ **Amazon ECS on EC2** cluster featuring ASG Mixed Instances (RI/On-Demand baseline + Spot burst), ECS Managed Scaling (85% target bin-packing), CIS-hardened IMDSv2 + SSM Launch Templates, and `gp3` EBS FinOps defaults.
