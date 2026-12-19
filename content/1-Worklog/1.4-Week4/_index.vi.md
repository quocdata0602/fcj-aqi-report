---
title: "Worklog Tuần 4"
date: 2026-10-30
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Thành thạo việc khởi tạo, kết nối và quản lý vòng đời máy ảo trên Amazon Elastic Compute Cloud (EC2).
* Biết cách dùng IAM Role (Instance Profile) gắn trực tiếp cho EC2 thay vì lưu cứng Access Key trên máy chủ.
* Tiếp tục khóa AWS Cloud Practitioner Essentials về mô hình trách nhiệm chung và bảo mật.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Học bài Compute Essentials with Amazon EC2:<br>&emsp;+ Tìm hiểu AMI, các dòng Instance Type, Key Pair, User Data và các tùy chọn mua (On-Demand, Spot, Savings Plans). | 26/10/2026 | 26/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Thực hành khởi chạy EC2 Instance trong VPC đã dựng:<br>&emsp;+ Tạo máy ảo Amazon Linux trên Public Subnet, gắn Security Group cho phép SSH từ IP cá nhân.<br>&emsp;+ Kết nối vào EC2 qua SSH và EC2 Instance Connect, cài thử dịch vụ web cơ bản. | 27/10/2026 | 27/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Thực hành lưu trữ gắn kèm và quản lý trạng thái EC2:<br>&emsp;+ Tạo và gắn thêm ổ đĩa Amazon EBS, tạo Snapshot sao lưu.<br>&emsp;+ Phân biệt sự thay đổi địa chỉ IP và chi phí giữa Stop và Terminate. | 28/10/2026 | 28/10/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/> |
| 5 | - Học và thực hành bài Instance Profiling with IAM Roles for EC2:<br>&emsp;+ Tạo IAM Role cấp quyền chỉ đọc S3 và gắn vào EC2 Instance qua Instance Profile.<br>&emsp;+ Chạy AWS CLI trên EC2 để liệt kê bucket S3 mà không cần chạy `aws configure` lưu khóa tĩnh; kiểm tra token tạm từ Instance Metadata Service (IMDSv2). | 29/10/2026 | 29/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - Học AWS Cloud Practitioner Essentials (Module 6):<br>&emsp;+ Shared Responsibility Model, AWS WAF, Shield, KMS, CloudTrail.<br>- Terminate các EC2 Instance thực hành và xóa EBS Snapshot không dùng. | 30/10/2026 | 30/10/2026 | <https://skillbuilder.aws/learn> |

### Kết quả đạt được tuần 4:

* Khởi chạy, kết nối SSH, gắn thêm ổ đĩa EBS và quản lý vòng đời máy ảo EC2 thành thạo.
* Áp dụng được IAM Role (Instance Profile) cho EC2 để gọi các dịch vụ AWS khác an toàn, không lưu cứng Access Key/Secret Key.
* Nắm rõ ranh giới bảo mật trong Shared Responsibility Model giữa AWS và người dùng.
