---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Bắt đầu dự án nhóm **Bản đồ sự cố cộng đồng trên AWS Serverless**: website cho người dùng báo cáo sự cố giao thông (ngập, kẹt xe, tai nạn, đường hỏng) kèm ảnh và vị trí.
* Phân tích bài toán, xác định phạm vi và thiết kế kiến trúc serverless.
* Thiết kế mô hình dữ liệu và dự toán chi phí.
* Dựng tầng lưu trữ, dữ liệu và các Lambda đầu tiên.

### Các công việc trong tuần:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - Họp nhóm, phân tích bài toán và đối tượng người dùng <br> - Xác định tiêu chí hoàn thành: gửi báo cáo kèm ảnh và vị trí, kiểm duyệt ảnh, bình chọn, tự hết hạn sau 24 giờ <br> - Thống nhất phạm vi: chưa làm đăng nhập, trang quản trị, ứng dụng di động | 09/11/2026   | 09/11/2026      | |
| 3   | - Thiết kế kiến trúc serverless và vẽ sơ đồ <br> - Chọn dịch vụ: CloudFront, WAF, S3, API Gateway, Lambda, DynamoDB, Rekognition, SNS, EventBridge, Amazon Location Service, CloudWatch <br> - Mô tả luồng dữ liệu: xem bản đồ, gửi báo cáo, kiểm duyệt, bình chọn, hết hạn | 10/11/2026   | 10/11/2026      | <https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html> |
| 4   | - Thiết kế mô hình dữ liệu DynamoDB: <br>&emsp; + Bảng `Incidents` với GSI `status-expiresAt-index` <br>&emsp; + Bảng `Votes` (khoá `incidentId` + `voterId`) <br>&emsp; + Vòng đời trạng thái: PENDING → APPROVED / REJECTED → EXPIRED <br> - Dự toán chi phí bằng AWS Pricing Calculator | 11/11/2026   | 11/11/2026      | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html> <br> <https://calculator.aws/> |
| 5   | - Chuẩn bị tài khoản: bật MFA, tạo cảnh báo AWS Budgets <br> - Tạo 2 bảng DynamoDB (on-demand, bật TTL) <br> - Tạo 2 bucket S3 (giao diện và ảnh), giữ Block all public access, lifecycle xoá ảnh sau 10 ngày <br> - Tạo SNS topic `map-moderation` gửi email cho người kiểm duyệt | 12/11/2026   | 12/11/2026      | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html> |
| 6   | - Viết Lambda `map-api`: truy vấn sự cố đã duyệt qua GSI, trả kèm presigned URL để xem ảnh <br> - Viết Lambda `map-report`: kiểm tra dữ liệu đầu vào, đổi toạ độ thành địa chỉ bằng Amazon Location (ReverseGeocode), lưu trạng thái PENDING, cấp presigned URL để tải ảnh lên | 13/11/2026   | 13/11/2026      | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html> |

### Kết quả đạt được tuần 9:

* Nhóm thống nhất được bài toán, phạm vi và tiêu chí hoàn thành của dự án.
* Hoàn thành sơ đồ kiến trúc serverless và giải thích được lý do chọn từng dịch vụ.
* Thiết kế được mô hình dữ liệu DynamoDB dùng GSI để lấy sự cố theo trạng thái và thời hạn, có dự toán chi phí ở mức demo.
* Dựng xong tầng dữ liệu và lưu trữ: 2 bảng DynamoDB, 2 bucket S3 riêng tư có lifecycle, SNS topic, cảnh báo chi phí.
* Viết xong 2 Lambda đầu tiên. Ảnh được tải thẳng từ trình duyệt lên S3 bằng presigned URL nên bucket không phải mở công khai.
