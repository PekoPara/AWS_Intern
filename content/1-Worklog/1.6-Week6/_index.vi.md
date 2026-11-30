---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Rèn kỹ năng thực hành mạng (networking) trên AWS.
* Hiểu cách phân phối nội dung với Amazon CloudFront.
* Tìm hiểu các kiến trúc ứng dụng có tính sẵn sàng cao (high availability).
* Thực hành kết nối nhiều môi trường VPC với nhau.
* Giám sát lưu lượng mạng bằng VPC Flow Logs.

### Các công việc trong tuần:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - **Lab 92: AWS Networking and Content Delivery** <br>&emsp; + Tìm hiểu sâu các thành phần VPC <br>&emsp; + Route 53 DNS endpoint và internal hosted zone <br>&emsp; + VPC Endpoint cho dịch vụ AWS và VPC Endpoint Service <br>&emsp; + Dọn dẹp tài nguyên | 19/10/2026   | 19/10/2026      | <https://000092.awsfcaj.com/> |
| 3   | - **Lab 94: CloudFront với S3 bucket origin** <br>&emsp; + Tạo S3 bucket, upload file index.html <br>&emsp; + Cấu hình Amazon CloudFront để phân phối nội dung tĩnh từ S3 <br>&emsp; + Dọn dẹp tài nguyên | 20/10/2026   | 20/10/2026      | <https://000094.awsfcaj.com/> |
| 4   | - Tìm hiểu kiến trúc có tính sẵn sàng cao: <br>&emsp; + Trụ cột Reliability trong AWS Well-Architected Framework <br>&emsp; + Triển khai trên nhiều Availability Zone <br>&emsp; + Application Load Balancer kết hợp Auto Scaling Group <br>&emsp; + RDS Multi-AZ | 21/10/2026   | 21/10/2026      | <https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html> |
| 5   | - **Lab 19: VPC Peering** <br>&emsp; + Cập nhật Network ACL, tạo Peering Connection <br>&emsp; + Cập nhật route table, cấu hình cross-peer DNS <br> - **Lab 20: AWS Transit Gateway** <br>&emsp; + Tạo Transit Gateway kết nối 4 VPC <br>&emsp; + Tạo Transit Gateway route table và thêm route vào route table của VPC <br>&emsp; + Dọn dẹp tài nguyên | 22/10/2026   | 22/10/2026      | <https://000019.awsfcaj.com/> <br> <https://000020.awsfcaj.com/> |
| 6   | - **Lab 74: Giám sát hạ tầng mạng với VPC Flow Logs** <br>&emsp; + Tạo và bật VPC Flow Logs, đẩy log về CloudWatch Logs <br>&emsp; + Đọc và phân tích các bản ghi ACCEPT / REJECT <br>&emsp; + Dọn dẹp tài nguyên | 23/10/2026   | 23/10/2026      | <https://000074.awsfcaj.com/> |

### Kết quả đạt được tuần 6:

* Hiểu sâu hơn các thành phần của VPC; biết dùng VPC Endpoint để truy cập dịch vụ AWS mà không đi qua Internet, và dùng Route 53 internal hosted zone cho DNS nội bộ.
* Host được trang web tĩnh trên S3 và phân phối qua CloudFront; hiểu cách CloudFront cache nội dung tại edge location để giảm độ trễ.
* Nắm được các nguyên tắc thiết kế high availability: chạy trên nhiều AZ, dùng Load Balancer và Auto Scaling, cơ sở dữ liệu Multi-AZ.
* Kết nối được các VPC bằng VPC Peering và bằng Transit Gateway; hiểu Peering phù hợp với ít VPC, còn Transit Gateway phù hợp khi có nhiều VPC cần nối với nhau.
* Bật và đọc được VPC Flow Logs để theo dõi lưu lượng được chấp nhận hay bị chặn, phục vụ việc xử lý sự cố mạng.
