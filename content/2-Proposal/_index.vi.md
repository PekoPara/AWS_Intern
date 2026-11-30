---
title: "Bản đề xuất"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Bản đồ sự cố cộng đồng
## Website báo cáo sự cố giao thông theo thời gian thực trên AWS Serverless

**Nhóm:** DongCamCongKho

| Thành viên | Mã số sinh viên |
| --- | --- |
| Lê Đức Gia Bảo | SE203495 |
| Huỳnh Quang Trí | SE203594 |

### 1. Tóm tắt điều hành
Bản đồ sự cố cộng đồng là một website cho người đi đường báo cáo các sự cố đang xảy ra như ngập nước, kẹt xe, tai nạn hay đường hỏng. Mỗi báo cáo gồm loại sự cố, một ảnh chụp và vị trí trên bản đồ. Người khác mở web là thấy các sự cố quanh mình và có thể bình chọn sự cố đó còn hay đã hết.

Hệ thống chạy hoàn toàn trên các dịch vụ serverless của AWS ở region Singapore (`ap-southeast-1`). Ảnh được kiểm duyệt tự động bằng Amazon Rekognition trước khi hiện lên bản đồ, và báo cáo tự hết hạn sau 24 giờ để bản đồ luôn phản ánh tình hình mới nhất. Ở mức demo, chi phí ước tính khoảng **20 USD/tháng**, và gần như không tốn gì khi không có người dùng.

### 2. Tuyên bố vấn đề
*Vấn đề hiện tại*
Người tham gia giao thông thường chỉ biết đoạn đường phía trước bị ngập hay kẹt khi đã đi tới nơi. Thông tin trên mạng xã hội rải rác, khó tìm theo vị trí, và không ai biết bài đăng đó còn đúng hay đã cũ.

Khi tự làm một hệ thống như vậy, nhóm phải giải quyết các khó khăn sau:
- Nhận ảnh từ người lạ mà không mở công khai kho lưu trữ.
- Chặn ảnh phản cảm, ảnh không liên quan và spam.
- Loại bỏ báo cáo đã cũ để bản đồ không bị sai.
- Giữ chi phí thấp khi lượng người dùng còn ít và không đều.

*Giải pháp*
Website tĩnh được phân phối qua Amazon CloudFront có HTTPS, vì trình duyệt chỉ cho dùng camera và GPS trên HTTPS. Người dùng gửi báo cáo qua API Gateway và Lambda. Ảnh được tải thẳng từ trình duyệt lên S3 bằng presigned URL nên bucket vẫn riêng tư. Khi ảnh vào S3, một Lambda gọi Amazon Rekognition để kiểm duyệt, rồi mới cho hiện lên bản đồ. Bản đồ và việc đổi toạ độ thành địa chỉ dùng Amazon Location Service. EventBridge Scheduler định kỳ gọi Lambda dọn dẹp để đánh dấu báo cáo hết hạn.

*Lợi ích*
- Người đi đường có thêm nguồn thông tin theo vị trí, được cộng đồng xác nhận.
- Kiểm duyệt tự động giúp giảm công sức của người kiểm duyệt: họ chỉ nhận email khi có ảnh bị từ chối.
- Mô hình serverless tính tiền theo mức dùng, không phải trả tiền cho máy chủ chạy không.
- Nhóm thực hành được gần như toàn bộ kiến thức đã học trong kỳ thực tập: IAM, S3, Lambda, DynamoDB, API Gateway, CloudFront, WAF, CloudWatch.

### 3. Kiến trúc giải pháp

![Sơ đồ kiến trúc Bản đồ sự cố cộng đồng](/images/2-Proposal/architecture.jpg)

*Dịch vụ AWS sử dụng*
- *Amazon CloudFront*: một domain HTTPS duy nhất cho cả giao diện và API (`/api/*`).
- *AWS WAF*: Core rule set và giới hạn số request theo IP để chống spam.
- *Amazon S3*: 2 bucket riêng tư, một chứa giao diện (truy cập qua OAC), một chứa ảnh (tự xoá sau 10 ngày).
- *Amazon API Gateway*: REST API gồm 3 endpoint, có throttling.
- *AWS Lambda*: 5 function: xem sự cố, gửi báo cáo, bình chọn, kiểm duyệt, dọn dẹp.
- *Amazon DynamoDB*: bảng `Incidents` và `Votes`, chế độ on-demand.
- *Amazon Rekognition*: kiểm duyệt ảnh, không cần tự huấn luyện mô hình.
- *Amazon Location Service*: hiển thị bản đồ và đổi toạ độ thành địa chỉ (ReverseGeocode).
- *Amazon SNS*: gửi email cho người kiểm duyệt và cảnh báo lỗi.
- *Amazon EventBridge Scheduler*: chạy Lambda dọn dẹp mỗi 15 phút.
- *Amazon CloudWatch*: log và alarm.
- *AWS IAM, AWS Budgets*: phân quyền tối thiểu cho từng Lambda và cảnh báo chi phí.

*Luồng xử lý chính*
1. **Xem bản đồ:** trình duyệt tải giao diện từ CloudFront, gọi `GET /api/incidents` để lấy các sự cố đã duyệt (kèm link xem ảnh có thời hạn).
2. **Gửi báo cáo:** `POST /api/reports` → Lambda kiểm tra dữ liệu, đổi toạ độ thành địa chỉ, lưu ở trạng thái `PENDING` và trả về presigned URL. Trình duyệt thu nhỏ ảnh, xoá EXIF rồi tải ảnh lên S3.
3. **Kiểm duyệt:** S3 gọi Lambda kiểm duyệt. Bước 1 chặn ảnh phản cảm, bước 2 chỉ nhận ảnh có đường, xe, ngập, lửa hoặc khói. Kết quả là `APPROVED` hoặc `REJECTED`; ảnh bị từ chối được báo qua email.
4. **Bình chọn:** `POST /api/votes` → Lambda ghi phiếu và cập nhật bộ đếm trong cùng một transaction. Mỗi IP chỉ được bình chọn một lần cho mỗi sự cố; IP được băm trước khi lưu.
5. **Hết hạn:** EventBridge Scheduler gọi Lambda dọn dẹp, chuyển các báo cáo quá 24 giờ sang `EXPIRED`.

*Mô hình dữ liệu*
| Bảng | Khoá | Ghi chú |
| --- | --- | --- |
| `Incidents` | `incidentId` | GSI `status-expiresAt-index` để lấy sự cố theo trạng thái và thời hạn |
| `Votes` | `incidentId` + `voterId` | `voterId` là mã băm SHA-256 của IP kèm salt |

### 4. Triển khai kỹ thuật
*Các giai đoạn triển khai*
1. *Phân tích và thiết kế*: xác định bài toán, phạm vi, vẽ kiến trúc, chọn dịch vụ, thiết kế bảng DynamoDB.
2. *Dựng dữ liệu và backend*: tạo bảng, bucket, SNS topic; viết 5 Lambda bằng Node.js; cấp quyền IAM riêng cho từng function.
3. *API và giao diện*: API Gateway, CloudFront với 2 origin, giao diện bản đồ dùng MapLibre và Amazon Location.
4. *Kiểm duyệt, bình chọn, hết hạn*: Rekognition, DynamoDB transaction, EventBridge Scheduler.
5. *Bảo vệ, giám sát, tài liệu*: WAF, CloudWatch alarm, kiểm thử, hướng dẫn triển khai, dự toán chi phí.

*Yêu cầu kỹ thuật*
- Lambda dùng runtime Node.js 22.x và AWS SDK v3.
- Giao diện là HTML, CSS, JavaScript thuần, không cần bước build.
- Bản demo được triển khai bằng AWS CLI (script `deploy.mjs`), kèm hướng dẫn từng bước trên Console để người khác triển khai lại được.
- Bảo mật:
  - Không bucket nào mở công khai.
  - API Gateway chỉ nhận request đi qua CloudFront (kiểm tra header bí mật `X-Origin-Verify`).
  - API key bản đồ bị giới hạn quyền, domain và thời hạn.

*Phạm vi*
- **Trong phạm vi:** web chạy trên trình duyệt, một region, quy mô demo.
- **Ngoài phạm vi:** đăng nhập, trang quản trị, ứng dụng di động, xác minh sự cố có thật, làm mờ khuôn mặt và biển số.

### 5. Lộ trình & Mốc triển khai
| Thời gian | Công việc | Đầu ra |
| --- | --- | --- |
| Tuần 1–8 (14/09 – 06/11/2026) | Học nền tảng AWS và làm các lab FCJ | Kiến thức về IAM, VPC, EC2, S3, DynamoDB, Lambda, CloudFront, giám sát, IaC, container |
| Tuần 9 (09/11 – 13/11/2026) | Phân tích, thiết kế kiến trúc, dựng tầng dữ liệu và Lambda đầu tiên | Sơ đồ kiến trúc, bảng DynamoDB, bucket S3, 2 Lambda |
| Tuần 10 (16/11 – 20/11/2026) | Hoàn thiện backend, API Gateway, CloudFront, giao diện bản đồ | Luồng gửi và xem báo cáo chạy từ đầu đến cuối |
| Tuần 11 (23/11 – 27/11/2026) | EventBridge, WAF, CloudWatch, kiểm thử, viết tài liệu | Hệ thống hoàn chỉnh, hướng dẫn triển khai, dự toán chi phí |
| Tuần 12 (30/11 – 04/12/2026) | Tổng kết dự án, hoàn thiện báo cáo | Báo cáo thực tập hoàn chỉnh |

### 6. Ước tính ngân sách
Xem chi tiết trên [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=7b25fde59849c2a661d36cfa0a6e7b4e5edd3e83).

![Dự toán trên AWS Pricing Calculator](/images/2-Proposal/pricing-calculator.png)

*Giả định mức demo mỗi tháng*: 1.000 ảnh báo cáo, 100.000 lượt tải mảnh bản đồ, 100.000 lượt gọi API.

*Chi phí hạ tầng (USD/tháng)*
- AWS WAF: 8,12 (1 web ACL, 2 rule, 1 managed rule group).
- Amazon Location Service, bản đồ: 4,00 (100.000 mảnh bản đồ).
- Amazon Rekognition: 2,60 (1.000 ảnh kiểm duyệt + 1.000 ảnh gắn nhãn).
- Amazon CloudWatch: 0,55 (2 alarm, 0,5 GB log).
- Amazon API Gateway: 0,42 (100.000 request).
- Amazon DynamoDB: 0,30 (on-demand, 1 GB).
- AWS Lambda: 0,19 (104.000 lượt, 256 MB).
- Amazon S3: 0,05 (1 GB).
- Amazon Location Service, ReverseGeocode: khoảng 4 (1.000 lượt, cộng tay vì Calculator hiển thị 0).

*Tổng*: khoảng **20 USD/tháng** ở mức demo, chưa gồm CloudFront, SNS và EventBridge Scheduler (đều rất nhỏ ở quy mô này). Ở quy mô nhỏ (10.000 ảnh, 1 triệu lượt gọi API), tính nhẩm khoảng 120–130 USD/tháng.

*Cách giữ chi phí thấp*
- Nén ảnh còn cạnh dài tối đa 1600 px, giới hạn 3 MB.
- Chỉ gọi `DetectLabels` khi ảnh đã qua bước chặn nội dung phản cảm.
- DynamoDB on-demand, TTL, lifecycle S3, log giữ 14 ngày.
- Gỡ WAF và toàn bộ tài nguyên khi kết thúc demo.

### 7. Đánh giá rủi ro
*Ma trận rủi ro*
| Rủi ro | Ảnh hưởng | Khả năng |
| --- | --- | --- |
| Spam ảnh làm tăng chi phí | Cao | Trung bình |
| Kiểm duyệt sai: lọt ảnh xấu hoặc loại nhầm ảnh thật | Cao | Cao |
| Gian lận bình chọn bằng cách đổi IP | Trung bình | Trung bình |
| Ảnh chứa khuôn mặt, biển số xe | Cao | Trung bình |
| API key bản đồ bị dùng trộm | Trung bình | Thấp |
| Lambda kiểm duyệt lỗi nhiều lần | Trung bình | Thấp |

*Chiến lược giảm thiểu*
- Spam: WAF giới hạn theo IP, throttling ở API Gateway, giới hạn kích thước ảnh, cảnh báo AWS Budgets.
- Kiểm duyệt: cho phép chỉnh danh sách nhãn và ngưỡng tin cậy qua biến môi trường; người kiểm duyệt có thể duyệt lại bằng tay.
- Bình chọn: chấp nhận ở bản demo, hướng tới đăng nhập bằng Amazon Cognito.
- Quyền riêng tư: xoá EXIF trước khi tải lên, ảnh tự xoá sau 10 ngày.
- API key: chỉ cấp quyền Maps, giới hạn domain và đặt ngày hết hạn.
- Lỗi xử lý: alarm CloudWatch gửi email khi Lambda kiểm duyệt lỗi.

*Kế hoạch dự phòng*
- Nếu Rekognition loại nhầm nhiều, người kiểm duyệt sửa trạng thái trực tiếp trong DynamoDB.
- Nếu chi phí tăng bất thường, tắt CloudFront distribution và gỡ tài nguyên theo quy trình dọn dẹp đã viết sẵn.

### 8. Kết quả kỳ vọng
*Cải tiến kỹ thuật*
- Một website hoạt động thật với đủ luồng: báo cáo, kiểm duyệt, hiển thị, bình chọn, hết hạn.
- Không có máy chủ nào phải quản lý; mọi thành phần riêng tư chỉ truy cập được qua CloudFront.
- Có tài liệu triển khai và quy trình dọn dẹp đủ để người khác dựng lại hệ thống.

*Giá trị dài hạn*
- Làm nền để phát triển tiếp: đăng nhập bằng Cognito, trang kiểm duyệt, lọc ảnh theo từng loại sự cố, dead-letter queue, chuyển hạ tầng sang dạng mã (CDK hoặc CloudFormation).
- Mô hình có thể dùng lại cho các bài toán báo cáo cộng đồng khác như rác thải, đèn đường hỏng, cây đổ.
