---
title: "Worklog Tuần 5"
date: 2026-11-06
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Hiểu cơ chế lưu trữ đối tượng, các lớp lưu trữ (Storage Classes), quy tắc vòng đời (Lifecycle) và bảo mật trên Amazon S3.
* Triển khai thực tế một trang web tĩnh trên Amazon S3 và tìm hiểu cách kết hợp CloudFront để bảo mật truy cập.
* Tiếp tục học AWS Cloud Practitioner Essentials về giám sát, phân tích và mô hình định giá.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Học lý thuyết bài Static Website Hosting with Amazon S3:<br>&emsp;+ Khái niệm Bucket, Object Key, Prefix, đặt tên bucket duy nhất toàn cầu.<br>&emsp;+ So sánh các lớp lưu trữ S3 Standard, Standard-IA, Intelligent-Tiering và Glacier. | 02/11/2026 | 02/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Thực hành triển khai Static Website Hosting:<br>&emsp;+ Tạo S3 Bucket, tải lên các tệp `index.html`, `error.html`, CSS/JS.<br>&emsp;+ Bật Static Website Hosting và cấu hình Bucket Policy cho phép `s3:GetObject` để truy cập qua endpoint S3. | 03/11/2026 | 03/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Thực hành quản trị và bảo mật trên S3:<br>&emsp;+ Bật Versioning, cấu hình mã hóa mặc định SSE-S3 và thử quy tắc Lifecycle chuyển dữ liệu cũ sang lớp lưu trữ tiết kiệm.<br>&emsp;+ Tìm hiểu phương án giữ Block Public Access bật hoàn toàn và phân phối qua CloudFront Origin Access Control (OAC). | 04/11/2026 | 04/11/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/> |
| 5 | - Kiểm thử đồng bộ tệp lên S3 bằng AWS CLI (`aws s3 cp`, `aws s3 sync`) và dọn dẹp bucket thực hành sau khi hoàn tất. | 05/11/2026 | 05/11/2026 | <https://docs.aws.amazon.com/cli/latest/reference/s3/> |
| 6 | - Học AWS Cloud Practitioner Essentials (Module 7–8):<br>&emsp;+ Giám sát với CloudWatch/CloudTrail, tổng quan định giá AWS và công cụ AWS Pricing Calculator. | 06/11/2026 | 06/11/2026 | <https://skillbuilder.aws/learn> |

### Kết quả đạt được tuần 5:

* Triển khai thành công trang web tĩnh trên Amazon S3 và hiểu rõ cách viết Bucket Policy an toàn.
* Nắm được cơ chế phân lớp lưu trữ và vòng đời đối tượng trên S3, làm nền tảng cho kiến trúc Data Lake sau này.
* Hiểu ưu điểm của việc kết hợp CloudFront OAC để vừa phát HTTPS nhanh vừa khóa truy cập công khai trực tiếp vào S3.
