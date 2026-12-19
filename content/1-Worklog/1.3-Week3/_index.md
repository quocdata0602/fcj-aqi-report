---
title: "Week 3 Worklog"
date: 2026-10-23
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Master virtual networking architecture on AWS including VPC, CIDR, Public/Private Subnets, Route Tables, Internet Gateway, and NAT Gateway.
* Clearly distinguish the roles and behaviors of Security Groups (stateful) vs. Network ACLs (stateless).
* Continue studying AWS Cloud Practitioner Essentials covering Storage and Databases.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study theory for "Networking Essentials with Amazon VPC":<br>&emsp;+ IP range allocation with CIDR (e.g., `/16` for VPC and `/24` for each Subnet).<br>&emsp;+ Public Subnet and Private Subnet concepts across multiple Availability Zones. | 19/10/2026 | 19/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Practice creating a Custom VPC via Console:<br>&emsp;+ Create 2 Public Subnets and 2 Private Subnets across 2 Availability Zones.<br>&emsp;+ Create and attach an Internet Gateway (IGW) to the VPC. | 20/10/2026 | 20/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Configure routing and Internet connectivity:<br>&emsp;+ Create a Public Route Table pointing `0.0.0.0/0` to the Internet Gateway and associate it with Public Subnets.<br>&emsp;+ Explore NAT Gateway for Private Subnets and note its hourly billing charges when deployed. | 21/10/2026 | 21/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Practice network layer security:<br>&emsp;+ Configure Security Groups (Inbound/Outbound, cross-referencing by Security Group ID).<br>&emsp;+ Compare with Network ACLs and verify inbound/outbound traffic; clean up NAT/EIP resources after the lab to avoid charges. | 22/10/2026 | 22/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - Study AWS Cloud Practitioner Essentials (Module 5):<br>&emsp;+ Storage options (EBS, EFS, S3) and database overview (RDS, DynamoDB, Redshift). | 23/10/2026 | 23/10/2026 | <https://skillbuilder.aws/learn> |

### Week 3 Achievements:

* Built a standard Custom VPC with Public/Private Subnets across 2 Availability Zones, Route Tables, and an Internet Gateway.
* Clearly understood the differences between Security Groups and Network ACLs, opening only required ports instead of overly broad `0.0.0.0/0` rules.
* Became aware of hourly billed networking resources (NAT Gateway, unattached Elastic IPs) to proactively clean them up after each lab.
