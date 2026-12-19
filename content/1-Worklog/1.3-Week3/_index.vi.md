---
title: "Worklog Tuần 3"
date: 2026-10-23
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Nắm vững kiến trúc mạng ảo trên AWS gồm VPC, CIDR, Public/Private Subnet, Route Table, Internet Gateway và NAT Gateway.
* Phân biệt rõ vai trò và cơ chế hoạt động của Security Group (stateful) với Network ACL (stateless).
* Tiếp tục học AWS Cloud Practitioner Essentials phần Storage và Databases.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Học lý thuyết bài Networking Essentials with Amazon VPC:<br>&emsp;+ Cách chia dải địa chỉ IP bằng CIDR (ví dụ `/16` cho VPC và `/24` cho từng Subnet).<br>&emsp;+ Khái niệm Public Subnet và Private Subnet trên nhiều Availability Zone. | 19/10/2026 | 19/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Thực hành tạo Custom VPC trên Console:<br>&emsp;+ Tạo 2 Public Subnet và 2 Private Subnet trải đều 2 Availability Zone.<br>&emsp;+ Tạo và gắn Internet Gateway (IGW) vào VPC. | 20/10/2026 | 20/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Cấu hình định tuyến và kết nối ra Internet:<br>&emsp;+ Tạo Public Route Table trỏ `0.0.0.0/0` qua Internet Gateway và gắn cho Public Subnet.<br>&emsp;+ Tìm hiểu NAT Gateway cho Private Subnet và lưu ý chi phí tính theo giờ khi triển khai. | 21/10/2026 | 21/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Thực hành bảo mật lớp mạng:<br>&emsp;+ Cấu hình Security Group (Inbound/Outbound, tham chiếu chéo theo Security Group ID).<br>&emsp;+ So sánh với Network ACL và kiểm tra lưu lượng ra vào; dọn dẹp tài nguyên NAT/EIP sau bài lab để tránh phát sinh phí. | 22/10/2026 | 22/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - Học AWS Cloud Practitioner Essentials (Module 5):<br>&emsp;+ Các nhóm lưu trữ (EBS, EFS, S3) và tổng quan cơ sở dữ liệu (RDS, DynamoDB, Redshift). | 23/10/2026 | 23/10/2026 | <https://skillbuilder.aws/learn> |

### Kết quả đạt được tuần 3:

* Tự tay dựng được một Custom VPC chuẩn gồm Public/Private Subnet trên 2 Availability Zone, Route Table và Internet Gateway.
* Hiểu rõ sự khác biệt giữa Security Group và Network ACL, biết cách mở đúng cổng cần thiết thay vì mở `0.0.0.0/0` bừa bãi.
* Nhận thức được các tài nguyên mạng có tính phí theo giờ (NAT Gateway, Elastic IP không gắn) để chủ động dọn sau mỗi bài lab.
