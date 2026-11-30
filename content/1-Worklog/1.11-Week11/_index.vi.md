---
title: "Worklog Tuần 11"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Hoàn thiện luồng hết hạn tự động cho sự cố.
* Bảo vệ hệ thống khỏi spam và theo dõi lỗi.
* Kiểm thử toàn bộ hệ thống và sửa lỗi.
* Viết tài liệu, dự toán chi phí và quy trình gỡ bỏ tài nguyên.

### Các công việc trong tuần:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - Tạo lịch EventBridge Scheduler gọi `map-cleanup` mỗi 15 phút <br> - Kiểm tra hết hạn: sửa `expiresAt` trong DynamoDB rồi chạy thử, sự cố chuyển sang EXPIRED | 23/11/2026   | 23/11/2026      | <https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html> |
| 3   | - Tạo AWS WAF web ACL gắn vào CloudFront: <br>&emsp; + Managed rule Core rule set <br>&emsp; + Giới hạn 500 request / 5 phút cho mỗi IP <br>&emsp; + Giới hạn chặt hơn (20 request / 5 phút) cho `/api/reports` | 24/11/2026   | 24/11/2026      | <https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based.html> |
| 4   | - CloudWatch: đặt retention 14 ngày cho log group của các Lambda <br> - Tạo alarm cho lỗi `Errors` của `map-moderation` và `5XXError` của API, gửi về SNS topic | 25/11/2026   | 25/11/2026      | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html> |
| 5   | - Kiểm thử theo checklist: S3 và execute-api trả 403 khi gọi thẳng, gửi báo cáo, bình chọn 2 lần, hết hạn <br> - Sửa lỗi gặp phải: <br>&emsp; + Presigned URL chưa ký loại file → thêm `signableHeaders` <br>&emsp; + SDK có thể chèn checksum làm trình duyệt tải ảnh lỗi → đặt `requestChecksumCalculation: 'WHEN_REQUIRED'` <br>&emsp; + Ảnh bàn phím vẫn được duyệt → thêm bước 2 dùng `DetectLabels`, chỉ nhận ảnh có đường, xe, ngập, lửa, khói | 26/11/2026   | 26/11/2026      | [Workshop 5.5](../../5-workshop/5.5-testing/) |
| 6   | - Viết hướng dẫn triển khai từng bước và bảng lỗi thường gặp <br> - Hoàn thiện bản đề xuất, bảng rủi ro, dự toán chi phí <br> - Viết quy trình gỡ bỏ tài nguyên theo thứ tự để không tốn tiền | 27/11/2026   | 27/11/2026      | <https://calculator.aws/> |

### Kết quả đạt được tuần 11:

* Sự cố tự hết hạn sau 24 giờ nhờ EventBridge Scheduler và Lambda dọn dẹp, bản đồ không bị dữ liệu cũ làm sai.
* Hệ thống được bảo vệ bằng WAF và throttling của API Gateway, hạn chế spam ảnh làm tăng chi phí.
* Có log, có cảnh báo lỗi qua email; biết dùng CloudWatch Logs để tìm nguyên nhân khi API trả 403, 500 hay 502.
* Các kịch bản kiểm thử chính đều đạt và các lỗi trên đã được sửa. Còn một trường hợp chưa xử lý: ảnh có ô tô vẫn được duyệt khi chọn loại "Ngập nước", được ghi lại làm hướng phát triển.
* Có tài liệu đủ để người khác tự triển khai lại hệ thống, có dự toán chi phí và quy trình dọn dẹp.
* Nhận ra các giới hạn của bản demo (chưa có đăng nhập, chưa làm mờ khuôn mặt và biển số, chưa có dead-letter queue) và hướng cải tiến tiếp theo.
