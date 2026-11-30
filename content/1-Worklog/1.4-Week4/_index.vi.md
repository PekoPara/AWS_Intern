---
title: "Worklog Tuần 4"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Thực hành dựng mạng trên AWS với Amazon VPC và kết nối Site-to-Site VPN.
* Thực hành triển khai ứng dụng trên Amazon EC2 (Windows và Linux).
* Thực hành tạo và vận hành cơ sở dữ liệu với Amazon RDS.
* Cấp quyền cho ứng dụng truy cập dịch vụ AWS một cách an toàn bằng IAM Role.
* Làm quen với việc quản lý tài nguyên AWS bằng dòng lệnh: AWS CLI và AWS CloudShell.

### Các công việc trong tuần:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - **Lab 03: Amazon VPC và AWS Site-to-Site VPN** <br>&emsp; + Tìm hiểu tường lửa trong VPC: Security Group, Network ACL <br>&emsp; + Dựng VPC, subnet và triển khai EC2 instance <br>&emsp; + Thiết lập kết nối Site-to-Site VPN <br>&emsp; + Dọn dẹp tài nguyên | 05/10/2026   | 05/10/2026      | <https://000003.awsfcaj.com/> |
| 3   | - **Lab 04: Giới thiệu Amazon EC2** <br>&emsp; + Khởi tạo instance Windows Server 2025 và Amazon Linux <br>&emsp; + Triển khai ứng dụng Node.js "AWS User Management" trên Amazon Linux 2023 và trên Windows <br>&emsp; + Quản lý chi phí và quyền sử dụng EC2 với IAM <br>&emsp; + Dọn dẹp tài nguyên | 06/10/2026   | 06/10/2026      | <https://000004.awsfcaj.com/> |
| 4   | - **Lab 05: Bắt đầu với Amazon RDS** <br>&emsp; + Tạo RDS database instance <br>&emsp; + Khởi tạo EC2 và triển khai ứng dụng kết nối tới RDS <br>&emsp; + Backup và restore database <br>&emsp; + Dọn dẹp tài nguyên | 07/10/2026   | 07/10/2026      | <https://000005.awsfcaj.com/> |
| 5   | - **Lab 48: Cấp quyền cho ứng dụng truy cập dịch vụ AWS bằng IAM Role** <br>&emsp; + Dùng access key và tìm hiểu vì sao không nên dùng cách này <br>&emsp; + Gán IAM Role cho EC2 <br> - **Lab 49: Bắt đầu với AWS CloudShell** <br>&emsp; + Tạo môi trường CloudShell, dùng các lệnh cơ bản và AWS CLI | 08/10/2026   | 08/10/2026      | <https://000048.awsfcaj.com/> <br> <https://000049.awsfcaj.com/> |
| 6   | - **Lab 11: Bắt đầu với AWS CLI** <br>&emsp; + Cài đặt AWS CLI, kiểm tra tài nguyên qua CLI <br>&emsp; + Dùng CLI với Amazon S3, Amazon SNS, IAM và networking <br>&emsp; + Tạo EC2 bằng AWS CLI <br>&emsp; + Xử lý lỗi thường gặp và dọn dẹp tài nguyên | 09/10/2026   | 09/10/2026      | <https://000011.awsfcaj.com/> |

### Kết quả đạt được tuần 4:

* Dựng được VPC có subnet, cấu hình Security Group và Network ACL, và thiết lập được kết nối Site-to-Site VPN giữa môi trường giả lập on-premises và AWS.
* Khởi tạo và kết nối được EC2 instance Windows và Linux, triển khai được ứng dụng Node.js trên cả hai hệ điều hành.
* Tạo được cơ sở dữ liệu Amazon RDS, kết nối ứng dụng trên EC2 tới RDS, thực hiện được backup và restore.
* Hiểu vì sao không nên lưu access key trong ứng dụng và biết dùng IAM Role trên EC2 để cấp quyền an toàn hơn.
* Sử dụng được AWS CLI và AWS CloudShell để xem và tạo tài nguyên (S3, SNS, IAM, VPC, EC2) thay cho thao tác trên Console.
* Có thói quen dọn dẹp tài nguyên sau mỗi lab để tránh phát sinh chi phí.
