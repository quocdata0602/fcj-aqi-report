---
title: "Week 4 Worklog"
date: 2026-10-30
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Master launching, connecting to, and managing the lifecycle of virtual machines on Amazon Elastic Compute Cloud (EC2).
* Learn how to attach an IAM Role (Instance Profile) directly to EC2 instead of hardcoding Access Keys on the server.
* Continue AWS Cloud Practitioner Essentials covering the Shared Responsibility Model and security.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study "Compute Essentials with Amazon EC2":<br>&emsp;+ Learn about AMIs, Instance Type families, Key Pairs, User Data, and purchasing options (On-Demand, Spot, Savings Plans). | 26/10/2026 | 26/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Practice launching an EC2 Instance in the custom VPC:<br>&emsp;+ Launch an Amazon Linux instance in a Public Subnet with a Security Group allowing SSH from personal IP.<br>&emsp;+ Connect via SSH and EC2 Instance Connect, and install a basic web service. | 27/10/2026 | 27/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Practice attached storage and EC2 state management:<br>&emsp;+ Create and attach an additional Amazon EBS volume, and create a backup Snapshot.<br>&emsp;+ Distinguish IP address changes and billing differences between Stop and Terminate. | 28/10/2026 | 28/10/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/> |
| 5 | - Study and practice "Instance Profiling with IAM Roles for EC2":<br>&emsp;+ Create an IAM Role granting S3 read-only access and attach it to an EC2 Instance via Instance Profile.<br>&emsp;+ Run AWS CLI on EC2 to list S3 buckets without running `aws configure` to store static keys; verify temporary tokens via Instance Metadata Service (IMDSv2). | 29/10/2026 | 29/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - Study AWS Cloud Practitioner Essentials (Module 6):<br>&emsp;+ Shared Responsibility Model, AWS WAF, Shield, KMS, CloudTrail.<br>- Terminate practice EC2 instances and delete unused EBS Snapshots. | 30/10/2026 | 30/10/2026 | <https://skillbuilder.aws/learn> |

### Week 4 Achievements:

* Proficiently launched, SSH-connected to, attached EBS volumes to, and managed the lifecycle of EC2 instances.
* Applied IAM Roles (Instance Profiles) for EC2 to securely call other AWS services without hardcoding Access Keys or Secret Keys.
* Clearly understood the security boundary between AWS and the customer in the Shared Responsibility Model.
