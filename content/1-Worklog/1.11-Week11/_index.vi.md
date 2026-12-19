---
title: "Worklog Tuần 11"
date: 2026-12-16
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Chuẩn hóa thư mục `04-analytics-ops/`, rà soát bảo mật (ẩn AWS Account ID, loại file nháp) và đẩy code sạch lên nhánh `feat/04-analytics-ops`.
* Tinh chỉnh giao diện 2 trang Dashboard QuickSight, hoàn thiện sơ đồ kiến trúc draw.io, đối chiếu lại tài liệu giá AWS mới nhất tại `ap-southeast-2` để kiểm soát chi phí và nhập lên `calculator.aws`.
* Kiểm thử tích hợp 4 phần cùng nhóm và bắt đầu viết báo cáo thực tập (Worklog 12 tuần, tài liệu Workshop Phần 4) — chưa quay video demo.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Dọn sạch nhánh `feat/04-analytics-ops`: sắp xếp đúng thứ tự `01_create_tables.sql` → `02_build_gold_star_schema.sql` → `03_analytics_queries.sql`, bổ sung `README.md`, `quicksight/datasets.sql`, `quicksight/DASHBOARD_SPEC.md`.<br>- Quét bảo mật 8 file (0 khóa truy cập/email rò rỉ), ẩn Account ID thành `<AWS_ACCOUNT_ID>` và push lên GitHub. | 14/12/2026 | 14/12/2026 | <https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html> |
| 3 | - Tinh chỉnh thẩm mỹ QuickSight Dashboard: sắp xếp thanh lọc 1 hàng ngang, áp dụng Top 10 trạm cho Trang 1, làm tròn 1 chữ số thập phân, đồng bộ mã màu 5 mức US EPA và tô màu Scorecard ở Trang 2.<br>- Chụp ảnh màn hình đầy đủ Athena, S3 `gold/star_schema/`, 2 trang QuickSight, CloudWatch và AWS Budgets làm minh chứng AWS Console. | 15/12/2026 | 15/12/2026 | <https://docs.aws.amazon.com/quicksight/latest/user/working-with-visuals.html> |
| 4 | - Đọc lại tài liệu bảng giá chính thức mới nhất của AWS tại `ap-southeast-2` (gồm DynamoDB On-Demand sau đợt giảm 50% và cơ chế tính phí QuickSight/AWS Quick ngay cả trong gói dùng thử) để bảo đảm không bị lố chi phí, sau đó nhập số liệu lên `calculator.aws` xuất tệp ước tính và link chia sẻ.<br>- Hoàn thiện sơ đồ kiến trúc draw.io dùng bộ icon AWS mới nhất và xuất tệp `.xml` + `.png`. | 16/12/2026 | 16/12/2026 | <https://calculator.aws/> |
| 5 | - Kiểm thử tích hợp toàn luồng 4 giai đoạn cùng Hải, Bảo và Hoàng (Ingestion → S3 Parquet & DynamoDB → chặn dữ liệu bẩn SQS/SNS → Web CloudFront → Athena, QuickSight và CloudWatch) và chuẩn bị ghép nhánh `feat/01..04` vào `dev`. | 17/12/2026 | 17/12/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/analytics-lens/> |
| 6 | - Bắt đầu viết báo cáo thực tập theo mẫu FCAJ: soạn chi tiết Daily Worklog 12 tuần (song ngữ VI/EN và bản Word `.docx`), biên tập tài liệu Workshop Phần 4 và phác thảo kịch bản quay demo cho tuần sau.<br>- Tiếp tục học phần Data Security, Governance và Labs trong Data Engineering on AWS Learning Plan. | 18/12/2026 | 18/12/2026 | <https://hcm-rules.awsfcaj.com/> |

### Kết quả đạt được tuần 11:

* Hoàn thiện và đẩy bộ mã nguồn `04-analytics-ops/` sạch, đã ẩn Account ID lên GitHub không phát sinh xung đột khi ghép nhánh.
* Hoàn tất tinh chỉnh Dashboard QuickSight, sơ đồ kiến trúc draw.io, bảng ước tính chi phí Sydney trên `calculator.aws` và kiểm thử tích hợp 4 giai đoạn.
* Hoành thành khung và bản nháp chính của báo cáo thực tập (Worklog 12 tuần và tài liệu Workshop Phần 4), sẵn sàng cho tuần cuối hoàn thiện, quay demo và nộp bài.
