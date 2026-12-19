---
title: "Worklog Tuần 9"
date: 2026-12-04
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Lên kế hoạch triển khai chung cho cả nhóm, chốt phân công công việc từng thành viên, mốc bàn giao và bắt đầu bắt tay vào triển khai.
* Thiết lập cấu trúc repository Git, khảo sát dữ liệu lịch sử OpenAQ/Open-Meteo và thiết kế tầng Gold Star Schema (5 Dim + 3 Fact).
* Đọc kỹ tài liệu chính thức của AWS song song với quá trình làm để chọn đúng dịch vụ, cấu hình chuẩn và không bị vượt chi phí.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Họp lên kế hoạch triển khai chung cho cả nhóm, chốt phân chia công việc chi tiết theo 4 phần (TV1–TV4), thống nhất ranh giới S3, region `ap-southeast-2` và mốc bàn giao giữa các giai đoạn.<br>- Khởi tạo cấu trúc 4 thư mục trên repository chung (`00-infrastructure` đến `04-analytics-ops`), phân nhánh `feat/04-analytics-ops` và cấu hình chặn file dữ liệu nặng (`*.csv.gz`, `*.parquet`). | 30/11/2026 | 30/11/2026 | <https://git-scm.com/docs> |
| 3 | - Bắt đầu triển khai phần việc được giao: kiểm tra siêu dữ liệu 34 trạm OpenAQ tại Việt Nam (`stations_vn.json`), xác định phạm vi lịch sử tập trung tại Hà Nội và TP. Hồ Chí Minh còn Đà Nẵng, Hải Phòng, Cần Thơ đi theo luồng hằng giờ AQICN.<br>- Đọc tài liệu chính thức của AWS về định dạng Parquet, Partition Projection và giới hạn Free Tier của từng dịch vụ để tránh cấu hình sai gây phát sinh phí. | 01/12/2026 | 01/12/2026 | <https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html> |
| 4 | - Thiết kế chi tiết mô hình Gold Star Schema (5 Dim + 3 Fact) trong `GOLD_STAR_SCHEMA.md`:<br>&emsp;+ 5 bảng chiều dùng chung: `dim_city`, `dim_date`, `dim_time_slot`, `dim_aqi_category` (khớp 6 mức ngưỡng US EPA 2024+), `dim_station`.<br>&emsp;+ 3 bảng sự kiện tách theo đúng 3 độ mịn: `fact_history_pm25_weather`, `fact_history_pm_daily_aqi`, `fact_daily_city_summary`. | 02/12/2026 | 02/12/2026 | <https://docs.aws.amazon.com/athena/latest/ug/ctas.html> |
| 5 | - Viết sẵn kịch bản SQL khai báo bảng nguồn (`01_create_tables.sql`) và câu lệnh CTAS xuất vật lý Parquet vào `s3://.../gold/star_schema/` (`02_build_gold_star_schema.sql`), tách riêng khỏi `gold/city_daily_summary/` của TV2.<br>- Đối chiếu tài liệu giá AWS (DynamoDB, S3 Lifecycle, CloudWatch, Budgets) và kiểm tra 2 AWS Budgets trên tài khoản nhóm (`Gioi-han-20-USD`, `My Monthly Cost Budget`) để theo dõi sát chi phí ngay từ lúc mới bắt đầu. | 03/12/2026 | 03/12/2026 | <https://aws.amazon.com/pricing/> |
| 6 | - Soạn sẵn file JSON cấu hình CloudWatch Dashboard (`cloudwatch-dashboard.json`) gồm 9 biểu đồ phủ đủ 4 hàm Lambda, SQS/DLQ Alarm, SNS, REST API Gateway và DynamoDB.<br>- Học song song các bài về Data Ingestion, Parquet và tối ưu lưu trữ trong Data Engineering on AWS Learning Plan. | 04/12/2026 | 04/12/2026 | <https://skillbuilder.aws/learn> |

### Kết quả đạt được tuần 9:

* Hoàn tất kế hoạch chung, phân chia đầu việc rõ ràng cho cả 4 thành viên và bắt đầu triển khai đồng bộ theo các nhánh `feat/01..04`.
* Chốt xong thiết kế Lược đồ hình sao tầng Vàng (5 bảng Dim, 3 bảng Fact) cùng toàn bộ mã SQL Athena và JSON CloudWatch.
* Chủ động đọc kỹ tài liệu chính thức của AWS trước khi triển khai, đảm bảo dùng đúng dịch vụ, cấu hình gọn và kiểm soát chi phí ngay từ đầu.
