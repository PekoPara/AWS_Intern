---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Hiểu cơ chế tự động mở rộng (auto scaling) và tính sẵn sàng (availability) của ứng dụng.
* Giám sát hạ tầng AWS bằng Amazon CloudWatch.
* Tìm hiểu quản lý DNS với Amazon Route 53.
* Thực hành các thao tác với cơ sở dữ liệu NoSQL.

### Các công việc trong tuần:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - **Lab 06: Triển khai ứng dụng FCAJ Management với Auto Scaling Group** <br>&emsp; + Tạo Launch Template <br>&emsp; + Thiết lập Application Load Balancer và kiểm tra <br>&emsp; + Tạo Auto Scaling Group trên nhiều Availability Zone và kiểm tra khả năng tự mở rộng <br>&emsp; + Dọn dẹp tài nguyên | 12/10/2026   | 12/10/2026      | <https://000006.awsfcaj.com/> |
| 3   | - **Lab 08: Amazon CloudWatch** (phần 1) <br>&emsp; + Chuẩn bị 3 EC2 instance chạy workload mẫu và CloudWatch agent <br>&emsp; + CloudWatch Metrics: search expression, math expression, dynamic label | 13/10/2026   | 13/10/2026      | <https://000008.awsfcaj.com/> |
| 4   | - **Lab 08: Amazon CloudWatch** (phần 2) <br>&emsp; + CloudWatch Logs, truy vấn bằng Logs Insights, tạo metric filter từ dòng lỗi <br>&emsp; + CloudWatch Alarms gửi email qua Amazon SNS <br>&emsp; + CloudWatch Dashboards <br>&emsp; + Dọn dẹp tài nguyên | 14/10/2026   | 14/10/2026      | <https://000008.awsfcaj.com/> |
| 5   | - **Lab 10: Hybrid DNS với Route 53 Resolver** <br>&emsp; + Kết nối tới RDGW (Remote Desktop Gateway) <br>&emsp; + Triển khai Microsoft AD giả lập DNS on-premises <br>&emsp; + Cấu hình Route 53 Resolver (inbound/outbound endpoint, forwarding rule) <br>&emsp; + Dọn dẹp tài nguyên | 15/10/2026   | 15/10/2026      | <https://000010.awsfcaj.com/> |
| 6   | - **Lab 60: Làm việc với Amazon DynamoDB** <br>&emsp; + Tìm hiểu table, partition key và sort key <br>&emsp; + Dùng AWS SDK cho Python (boto3) để tạo table, thêm, đọc, sửa, xoá item <br>&emsp; + Dọn dẹp tài nguyên | 16/10/2026   | 16/10/2026      | <https://000060.awsfcaj.com/> |

### Kết quả đạt được tuần 5:

* Triển khai được ứng dụng với Launch Template, Application Load Balancer và Auto Scaling Group; hiểu cách chúng phối hợp để ứng dụng tự mở rộng theo tải và vẫn chạy khi một Availability Zone gặp sự cố.
* Sử dụng được Amazon CloudWatch để giám sát hạ tầng:
  * Xem và kết hợp metric bằng search expression và math expression.
  * Đọc log, truy vấn bằng Logs Insights và chuyển dòng lỗi thành metric.
  * Tạo alarm gửi email qua SNS khi lỗi tăng đột biến.
  * Gom các biểu đồ lên một dashboard.
* Hiểu Route 53 và Route 53 Resolver, dựng được hệ thống DNS hybrid để phân giải tên giữa môi trường on-premises (Microsoft AD) và AWS.
* Thực hiện được các thao tác cơ bản với DynamoDB bằng Python (boto3).
