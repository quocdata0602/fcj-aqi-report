---
title: "Week 6 Worklog"
date: 2026-11-13
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Understand fully managed relational database architecture on Amazon RDS (Multi-AZ, Read Replicas, Automated Backups).
* Practice deploying RDS inside a Private Subnet and connecting securely from EC2 via Security Groups.
* Complete the final modules of AWS Cloud Practitioner Essentials.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study theory for "Database Essentials with Amazon RDS":<br>&emsp;+ Compare self-hosting a database on EC2 vs. using managed RDS.<br>&emsp;+ Distinguish Multi-AZ (high availability, failover) from Read Replica (read scaling). | 09/11/2026 | 09/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Prepare networking and launch an RDS Instance:<br>&emsp;+ Create a DB Subnet Group spanning Private Subnets across 2 Availability Zones.<br>&emsp;+ Launch a Free Tier MySQL/PostgreSQL database (`db.t3.micro`/`db.t4g.micro`) with Public Access disabled. | 10/11/2026 | 10/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Practice secure connection and SQL operations:<br>&emsp;+ Configure the RDS Security Group to open port 3306/5432 only for the EC2 Security Group.<br>&emsp;+ Connect from EC2 to the RDS endpoint, create a sample table, insert, and query verification data. | 11/11/2026 | 11/11/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/> |
| 5 | - Practice backup and recovery on RDS:<br>&emsp;+ Inspect Automated Backups, create a manual DB Snapshot, and learn about Point-in-Time Recovery (PITR).<br>&emsp;+ Delete the practice RDS Instance and Snapshot after finishing the lab to avoid charges. | 12/11/2026 | 12/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - Study AWS Cloud Practitioner Essentials (Modules 9–10):<br>&emsp;+ Migration & Innovation (CAF, 6 Rs) and the 6 pillars of the AWS Well-Architected Framework. | 13/11/2026 | 13/11/2026 | <https://skillbuilder.aws/learn> |

### Week 6 Achievements:

* Successfully deployed Amazon RDS in a Private Subnet and established secure internal connectivity from EC2 without Public Access.
* Clearly distinguished use cases for Multi-AZ, Read Replicas, and automated backup mechanisms on RDS.
* Grasped the 6 pillars of the AWS Well-Architected Framework to apply to the team project design.
