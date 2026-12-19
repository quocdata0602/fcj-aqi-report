---
title: "Week 5 Worklog"
date: 2026-11-06
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Understand object storage mechanics, Storage Classes, Lifecycle rules, and security on Amazon S3.
* Deploy a real static website on Amazon S3 and explore combining it with CloudFront for secure access.
* Continue AWS Cloud Practitioner Essentials covering monitoring, analytics, and pricing models.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study theory for "Static Website Hosting with Amazon S3":<br>&emsp;+ Concepts of Bucket, Object Key, Prefix, and globally unique bucket naming.<br>&emsp;+ Compare S3 Standard, Standard-IA, Intelligent-Tiering, and Glacier storage classes. | 02/11/2026 | 02/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Practice deploying Static Website Hosting:<br>&emsp;+ Create an S3 Bucket and upload `index.html`, `error.html`, CSS/JS files.<br>&emsp;+ Enable Static Website Hosting and configure a Bucket Policy allowing `s3:GetObject` for access via the S3 endpoint. | 03/11/2026 | 03/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Practice S3 governance and security:<br>&emsp;+ Enable Versioning, configure default SSE-S3 encryption, and test Lifecycle rules to transition older data to cost-effective tiers.<br>&emsp;+ Explore keeping Block Public Access fully enabled and distributing via CloudFront Origin Access Control (OAC). | 04/11/2026 | 04/11/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/> |
| 5 | - Test syncing files to S3 using AWS CLI (`aws s3 cp`, `aws s3 sync`) and clean up practice buckets after completion. | 05/11/2026 | 05/11/2026 | <https://docs.aws.amazon.com/cli/latest/reference/s3/> |
| 6 | - Study AWS Cloud Practitioner Essentials (Modules 7–8):<br>&emsp;+ Monitoring with CloudWatch/CloudTrail, AWS pricing overview, and the AWS Pricing Calculator. | 06/11/2026 | 06/11/2026 | <https://skillbuilder.aws/learn> |

### Week 5 Achievements:

* Successfully deployed a static website on Amazon S3 and understood how to write secure Bucket Policies.
* Mastered S3 storage tiering and object lifecycle mechanisms, laying the foundation for future Data Lake architectures.
* Understood the benefits of pairing CloudFront OAC to deliver fast HTTPS while blocking direct public access to S3.
