---
title: "Worklog Tuần 2"
date: 2026-10-16
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Hiểu rõ cơ chế phân quyền trên AWS thông qua IAM Users, Groups, Roles và Policies.
* Áp dụng nguyên tắc đặc quyền tối thiểu (Least Privilege) thay vì thao tác trực tiếp bằng tài khoản Root.
* Tiếp tục học AWS Cloud Practitioner Essentials về hạ tầng toàn cầu và mạng cơ bản.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Học lý thuyết bài Access Management with AWS IAM:<br>&emsp;+ Phân biệt Root User, IAM User, IAM Group và IAM Role.<br>&emsp;+ Đọc cấu trúc một JSON IAM Policy (Effect, Action, Resource, Condition). | 12/10/2026 | 12/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Thực hành tạo IAM Group và IAM User:<br>&emsp;+ Tạo nhóm quản trị và người dùng thao tác hằng ngày, gắn AWS Managed Policy phù hợp.<br>&emsp;+ Thiết lập Password Policy và bật MFA cho IAM User. | 13/10/2026 | 13/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Thực hành viết Customer Managed Policy theo nguyên tắc Least Privilege:<br>&emsp;+ Giới hạn quyền chỉ đọc/ghi trong một dịch vụ và một tài nguyên cụ thể.<br>&emsp;+ Kiểm thử quyền bằng IAM Policy Simulator để thấy rõ trường hợp Allow và Explicit Deny. | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/> |
| 5 | - Học cách đăng nhập theo Account Alias, tạo IAM Role cho dịch vụ AWS và tìm hiểu cơ chế cấp thông tin xác thực tạm thời qua AWS STS. | 15/10/2026 | 15/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - Học AWS Cloud Practitioner Essentials (Module 3–4):<br>&emsp;+ Regions, Availability Zones, Edge Locations.<br>&emsp;+ Tổng quan địa chỉ IP, VPC và kết nối mạng cơ bản trên AWS. | 16/10/2026 | 16/10/2026 | <https://skillbuilder.aws/learn> |

### Kết quả đạt được tuần 2:

* Hiểu cách đánh giá chính sách trong IAM (Explicit Deny luôn thắng Allow) và đọc viết được IAM Policy ở dạng JSON.
* Chuyển hoàn toàn sang làm việc bằng IAM User có MFA thay cho tài khoản Root.
* Nắm được khái niệm Region, Availability Zone và Edge Location trong hạ tầng toàn cầu của AWS.
