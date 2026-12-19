---
title: "Week 2 Worklog"
date: 2026-10-16
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Understand AWS permission mechanisms through IAM Users, Groups, Roles, and Policies.
* Apply the principle of Least Privilege instead of operating directly with the Root account.
* Continue studying AWS Cloud Practitioner Essentials covering global infrastructure and basic networking.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study theory for "Access Management with AWS IAM":<br>&emsp;+ Distinguish Root User, IAM User, IAM Group, and IAM Role.<br>&emsp;+ Read the structure of a JSON IAM Policy (Effect, Action, Resource, Condition). | 12/10/2026 | 12/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Practice creating IAM Groups and IAM Users:<br>&emsp;+ Create an admin group and a daily-operations user, attaching appropriate AWS Managed Policies.<br>&emsp;+ Configure Password Policy and enable MFA for the IAM User. | 13/10/2026 | 13/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Practice writing a Customer Managed Policy following Least Privilege:<br>&emsp;+ Restrict read/write permissions to a specific service and resource.<br>&emsp;+ Test permissions with IAM Policy Simulator to observe Allow and Explicit Deny behavior. | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/> |
| 5 | - Learn how to sign in using an Account Alias, create an IAM Role for AWS services, and understand temporary credentials via AWS STS. | 15/10/2026 | 15/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - Study AWS Cloud Practitioner Essentials (Modules 3–4):<br>&emsp;+ Regions, Availability Zones, Edge Locations.<br>&emsp;+ Overview of IP addressing, VPC, and basic networking on AWS. | 16/10/2026 | 16/10/2026 | <https://skillbuilder.aws/learn> |

### Week 2 Achievements:

* Understood IAM policy evaluation logic (Explicit Deny always overrides Allow) and learned to read and write JSON IAM policies.
* Transitioned completely to working with an MFA-enabled IAM User instead of the Root account.
* Grasped the concepts of Region, Availability Zone, and Edge Location in AWS Global Infrastructure.
