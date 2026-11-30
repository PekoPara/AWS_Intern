---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Hoàn thiện backend của dự án: bình chọn, kiểm duyệt ảnh và dọn dẹp sự cố hết hạn.
* Phân quyền IAM theo nguyên tắc quyền tối thiểu cho từng Lambda.
* Đưa API ra ngoài qua API Gateway và CloudFront một cách an toàn.
* Làm giao diện bản đồ và chạy được luồng gửi, xem báo cáo từ đầu đến cuối.

### Các công việc trong tuần:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - Viết Lambda `map-vote`: mỗi IP một phiếu cho mỗi sự cố (băm IP bằng SHA-256 kèm salt), ghi phiếu và tăng bộ đếm trong một DynamoDB transaction <br> - Viết Lambda `map-cleanup`: chuyển các sự cố quá hạn sang EXPIRED | 16/11/2026   | 16/11/2026      | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html> |
| 3   | - Viết Lambda `map-moderation` dùng Amazon Rekognition (DetectModerationLabels) để chặn ảnh phản cảm <br> - Gửi email qua SNS khi ảnh bị từ chối <br> - Cấu hình S3 Event Notification gọi Lambda khi có ảnh mới | 17/11/2026   | 17/11/2026      | <https://docs.aws.amazon.com/rekognition/latest/dg/moderation.html> |
| 4   | - Viết inline policy IAM riêng cho từng Lambda, chỉ cấp đúng action và tài nguyên cần dùng <br> - Tạo REST API trên API Gateway: `GET /api/incidents`, `POST /api/reports`, `POST /api/votes`, bật Lambda proxy integration <br> - Deploy stage `prod`, đặt throttling | 18/11/2026   | 18/11/2026      | <https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html> |
| 5   | - Cấu hình CloudFront với 2 origin: <br>&emsp; + S3 giao diện qua Origin Access Control (OAC) <br>&emsp; + API Gateway cho đường dẫn `/api/*`, gắn header bí mật `X-Origin-Verify` để chặn gọi thẳng vào API <br> - Cấu hình CORS cho bucket ảnh | 19/11/2026   | 19/11/2026      | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html> |
| 6   | - Làm giao diện web bản đồ bằng MapLibre và Amazon Location Service (API key giới hạn quyền và domain) <br> - Thu nhỏ ảnh và bỏ EXIF bằng Canvas trước khi tải lên <br> - Tải giao diện lên S3, kiểm tra luồng gửi báo cáo → kiểm duyệt → hiện trên bản đồ | 20/11/2026   | 20/11/2026      | <https://docs.aws.amazon.com/location/latest/developerguide/what-is.html> |

### Kết quả đạt được tuần 10:

* Hoàn thành đủ 5 Lambda của backend: xem sự cố, gửi báo cáo, bình chọn, kiểm duyệt, dọn dẹp.
* Kiểm duyệt ảnh tự động bằng Rekognition: chặn ảnh phản cảm, báo cho người kiểm duyệt qua email.
* Dùng DynamoDB transaction để chống bình chọn trùng mà không làm sai bộ đếm.
* Mỗi Lambda chỉ có đúng quyền nó cần (least privilege).
* Web và API dùng chung một domain CloudFront có HTTPS. Bucket S3 và API Gateway không truy cập trực tiếp được từ bên ngoài.
* Chạy được luồng chính từ đầu đến cuối: mở bản đồ, gửi báo cáo kèm ảnh, ảnh được duyệt rồi hiện trên bản đồ.
