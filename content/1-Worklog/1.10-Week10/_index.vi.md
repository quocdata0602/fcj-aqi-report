---
title: "Worklog Tuần 10"
date: 2026-12-11
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Triển khai thật trên AWS (`ap-southeast-2`) 4 bảng nguồn Athena và 8 bảng vật lý Gold Star Schema từ dữ liệu TV2 bàn giao (kể cả bản cập nhật đầy đủ `/all/`).
* Dựng và xuất bản hoàn chỉnh Amazon QuickSight Dashboard gồm 2 trang tách biệt kèm lịch Incremental Refresh tự động hằng đêm lúc 00:45.
* Import CloudWatch Dashboard `urban-aqi-pj-dashboard` và tiếp tục học phần Athena/QuickSight trong Data Engineering on AWS Learning Plan.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Nhận bàn giao dữ liệu Silver/Gold từ TV1 và TV2; cấu hình Athena Query result location tại `s3://.../athena-results/` và chạy `01_create_tables.sql`.<br>- Xử lý lỗi thực tế khi đọc `gold_city_daily_summary` (`HIVE_BAD_DATA`: khớp kiểu `BIGINT` cho `aqi_observation_count` và `DOUBLE` cho `weather_observation_count`). | 07/12/2026 | 07/12/2026 | <https://docs.aws.amazon.com/athena/latest/ug/> |
| 3 | - Chạy `02_build_gold_star_schema.sql` tạo vật lý 8 bảng Parquet+Snappy tại `gold/star_schema/`.<br>- Xử lý lỗi `timestamp(0)` của hàm `SEQUENCE` trong `dim_date` trên Athena v3 bằng `CAST(full_date AS DATE)`. | 08/12/2026 | 08/12/2026 | <https://docs.aws.amazon.com/athena/latest/ug/ctas.html> |
| 4 | - Import `cloudwatch-dashboard.json` tạo `urban-aqi-pj-dashboard` (9 biểu đồ) và chuyển trục thời gian sang giờ Việt Nam (UTC+07:00).<br>- Kết nối Amazon QuickSight (AWS Quick) tại `ap-southeast-2` vào Athena & S3; tạo 3 tập dữ liệu SPICE bằng Custom SQL (`Hourly PM2.5 and Weather`, `Daily EPA AQI Tiers`, `Daily 5 Cities AQI`). | 09/12/2026 | 09/12/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/> |
| 5 | - Dựng Trang 1 (`Historical PM2.5 Analysis (2024–2026)`): bộ lọc dùng chung + nút View By (`truncDate`), 4 thẻ KPI đồng bộ, Trendline kèm ngưỡng WHO (15) & US EPA (35,4), Donut 5 mức màu EPA, xếp hạng trạm, tác động tốc độ gió và lượng mưa.<br>- Dựng Trang 2 (`5-City Daily Air Quality Tracker`): bộ lọc Date, Region → City, 4 thẻ KPI thuần AQI, xu hướng 5 thành phố, biên độ Min/Avg/Max, so sánh 3 miền Bắc–Trung–Nam và bảng Scorecard tô màu có điều kiện. | 10/12/2026 | 10/12/2026 | <https://docs.aws.amazon.com/quicksight/latest/user/> |
| 6 | - Cấu hình Incremental Refresh (cột `Date`, cửa sổ lùi 3 ngày, lịch hằng ngày 00:45 giờ Việt Nam) đọc trực tiếp `gold_city_daily_summary` với `CAST(g."date" AS DATE)` để tự chạy qua năm 2027.<br>- Sau khi TV2 cập nhật bản lịch sử đầy đủ `/all/` (commit `21d5669`), đổi `LOCATION` 2 bảng nguồn sang `/all/` (tránh trùng `part2/`), build lại 3 bảng Gold (`dim_station = 41`, `fact_history_pm25_weather = 476.716`, `fact_history_pm_daily_aqi = 10.862`), làm mới SPICE và học tiếp phần BI & Analytics trong Data Engineering on AWS Learning Plan. | 11/12/2026 | 11/12/2026 | <https://docs.aws.amazon.com/quicksight/latest/user/refreshing-imported-data.html> |

### Kết quả đạt được tuần 10:

* Triển khai xong 8 bảng Gold Star Schema vật lý trên bộ dữ liệu đầy đủ `/all/` (31 trạm Hà Nội + 2 trạm TP. Hồ Chí Minh, 476.716 giờ PM2.5, 6.098 ngày-trạm PM2.5 đạt chuẩn 24h).
* Xuất bản thành công QuickSight Dashboard 2 trang hoàn chỉnh có cơ chế Incremental Refresh tự động lúc 00:45 hằng ngày (liên tục tra cứu tài liệu chính thức AWS về Athena v3, SPICE và bảng giá để cấu hình chuẩn, không bị lố chi phí).
* Đưa vào hoạt động CloudWatch Dashboard `urban-aqi-pj-dashboard` (9 biểu đồ theo giờ VN) xác nhận 4 hàm Lambda không phát sinh lỗi và DLQ Alarm ở trạng thái `OK`.
