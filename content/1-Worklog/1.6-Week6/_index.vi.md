---
title: "Worklog Tuần 6"
date: 2026-11-13
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Hiểu kiến trúc cơ sở dữ liệu được quản lý hoàn toàn trên Amazon RDS (Multi-AZ, Read Replica, Automated Backups).
* Thực hành tạo RDS trong Private Subnet và kết nối an toàn từ EC2 thông qua Security Group.
* Tiết tục hoàn tất các module cuối của khóa AWS Cloud Practitioner Essentials.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Học lý thuyết bài Database Essentials with Amazon RDS:<br>&emsp;+ So sánh tự cài cơ sở dữ liệu trên EC2 với dùng dịch vụ quản lý RDS.<br>&emsp;+ Phân biệt Multi-AZ (sẵn sàng cao, dự phòng lỗi) với Read Replica (mở rộng tải đọc). | 09/11/2026 | 09/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Chuẩn bị mạng và khởi tạo RDS Instance:<br>&emsp;+ Tạo DB Subnet Group gồm các Private Subnet ở 2 Availability Zone.<br>&emsp;+ Khởi tạo cơ sở dữ liệu MySQL/PostgreSQL thuộc gói Free Tier (`db.t3.micro`/`db.t4g.micro`), tắt Public Access. | 10/11/2026 | 10/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Thực hành kết nối an toàn và thao tác SQL:<br>&emsp;+ Cấu hình Security Group của RDS chỉ mở cổng 3306/5432 cho nguồn là Security Group của EC2.<br>&emsp;+ Kết nối từ EC2 vào RDS endpoint, tạo bảng mẫu, chèn và truy vấn dữ liệu kiểm chứng. | 11/11/2026 | 11/11/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/> |
| 5 | - Thực hành sao lưu và phục hồi trên RDS:<br>&emsp;+ Kiểm tra Automated Backup, tạo DB Snapshot thủ công và tìm hiểu Point-in-Time Recovery (PITR).<br>&emsp;+ Xóa RDS Instance và Snapshot thực hành sau khi xong bài lab để tránh tốn phí. | 12/11/2026 | 12/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - Học AWS Cloud Practitioner Essentials (Module 9–10):<br>&emsp;+ Migration & Innovation (CAF, 6 Rs) và 6 trụ cột của AWS Well-Architected Framework. | 13/11/2026 | 13/11/2026 | <https://skillbuilder.aws/learn> |

### Kết quả đạt được tuần 6:

* Triển khai thành công Amazon RDS trong Private Subnet và kết nối nội bộ an toàn từ EC2 không cần mở Public Access.
* Phân biệt rõ trường hợp dùng Multi-AZ, Read Replica và cơ chế sao lưu tự động trên RDS.
* Nắm được 6 trụ cột của AWS Well-Architected Framework để áp dụng vào thiết kế dự án nhóm.
