---
title: "Worklog Tuần 8"
date: 2026-11-27
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Cùng nhóm thống nhất đề tài dự án cuối khóa, phạm vi dữ liệu và phân công nhiệm vụ rõ ràng cho 4 thành viên.
* Phác thảo kiến trúc tổng thể Data Lakehouse không máy chủ (Serverless) và bản đề xuất Proposal.
* Bắt đầu học lộ trình Data Engineering on AWS Learning Plans (includes labs) trên AWS Skill Builder.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Họp nhóm khảo sát ý tưởng và chốt đề tài: Serverless Urban Air Quality (AQI) & Weather Data Lakehouse theo dõi 5 đô thị lớn của Việt Nam (Hà Nội, TP. Hồ Chí Minh, Đà Nẵng, Hải Phòng, Cần Thơ).<br>- Xác định 2 nhóm người dùng tách biệt: người dân xem chỉ số 24h gần nhất qua Web và nhà quản lý phân tích lịch sử nhiều năm qua BI Dashboard. | 23/11/2026 | 23/11/2026 | <https://hcm-rules.awsfcaj.com/> |
| 3 | - Khảo sát nguồn dữ liệu thực tế:<br>&emsp;+ Nguồn dữ liệu lịch sử 2024–2026 từ OpenAQ (nồng độ µg/m³) và thời tiết lịch sử từ Open-Meteo.<br>&emsp;+ Nguồn dữ liệu theo giờ từ AQICN API và Open-Meteo Forecast.<br>- Học bài đầu tiên trong lộ trình Data Engineering on AWS Learning Plan (Modern Data Architecture on AWS). | 24/11/2026 | 24/11/2026 | <https://skillbuilder.aws/learn> |
| 4 | - Phân công 4 mảng triển khai cho 4 thành viên:<br>&emsp;+ TV1 (Hải): Hạ tầng & Thu thập dữ liệu (Ingestion / Raw Bronze).<br>&emsp;+ TV2 (Bảo): Làm sạch, kiểm định chất lượng dữ liệu & tổng hợp ngày (ETL / DQ / Silver–Gold).<br>&emsp;+ TV3 (Hoàng): Lưu trữ nóng DynamoDB, REST API & Web công khai CloudFront.<br>&emsp;+ TV4 (Quốc — bản thân): Phân tích dữ liệu tầng Vàng (Athena + Gold Star Schema), BI Dashboard QuickSight, Giám sát CloudWatch, Kiến trúc & Ước tính chi phí. | 25/11/2026 | 25/11/2026 | <https://docs.aws.amazon.com/whitepapers/latest/build-modern-data-streaming-analytics-architectures/> |
| 5 | - Thống nhất vùng triển khai chung Asia Pacific (Sydney) — `ap-southeast-2`, quy ước thư mục S3 theo kiến trúc Medallion (`bronze/`, `silver/`, `gold/`, `reports/`) và thống nhất bỏ phần Machine Learning để tập trung chiều sâu kỹ thuật dữ liệu. | 26/11/2026 | 26/11/2026 | <https://docs.aws.amazon.com/prescriptive-guidance/latest/modern-data-centric-use-cases/> |
| 6 | - Viết bản nháp Proposal, phác thảo sơ đồ luồng dữ liệu End-to-End và hoàn thành các bài học + lab về Data Lake trên S3 trong Data Engineering on AWS Learning Plan. | 27/11/2026 | 27/11/2026 | <https://skillbuilder.aws/learn> |

### Kết quả đạt được tuần 8:

* Chốt xong đề tài, kiến trúc Medallion 4 giai đoạn trên `ap-southeast-2` và ranh giới trách nhiệm giữa 4 thành viên.
* Hoàn thiện bản nháp Proposal với bài toán rõ ràng, nguồn dữ liệu thực và tách bạch luồng phục vụ nóng (DynamoDB) với luồng phân tích lạnh (S3/Athena/QuickSight).
* Bắt đầu lộ trình Data Engineering on AWS Learning Plan và nắm vững nguyên tắc thiết kế Data Lake trên S3.
