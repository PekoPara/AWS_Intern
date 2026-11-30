---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Có kiến thức về tự động hoá vận hành bằng serverless.
* Hiểu cách gắn tag và tổ chức tài nguyên.
* Tìm hiểu cách quản lý hạ tầng tập trung.
* Hiểu cách truy cập máy chủ từ xa an toàn bằng Session Manager.
* Rèn kỹ năng nền tảng về Infrastructure as Code (IaC).

### Các công việc trong tuần:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - **Lab 22: Tối ưu chi phí EC2 với Lambda** <br>&emsp; + Gắn tag cho EC2 instance <br>&emsp; + Tạo IAM Role cho Lambda <br>&emsp; + Viết Lambda function tự động start/stop instance theo tag <br>&emsp; + Kiểm tra kết quả và dọn dẹp tài nguyên | 26/10/2026   | 26/10/2026      | <https://000022.awsfcaj.com/> |
| 3   | - **Lab 27: Quản lý tài nguyên bằng Tag và Resource Groups** <br>&emsp; + Gắn tag cho tài nguyên, lọc tài nguyên theo tag <br>&emsp; + Tạo Resource Group dựa trên tag <br>&emsp; + Dọn dẹp tài nguyên | 27/10/2026   | 27/10/2026      | <https://000027.awsfcaj.com/> |
| 4   | - **Lab 31: Quản lý bản vá và chạy lệnh trên nhiều máy chủ với AWS Systems Manager** <br>&emsp; + Dùng Patch Manager để vá nhiều instance cùng lúc <br>&emsp; + Dùng Run Command để chạy lệnh trên nhiều instance <br>&emsp; + Dọn dẹp tài nguyên | 28/10/2026   | 28/10/2026      | <https://000031.awsfcaj.com/> |
| 5   | - **Lab 58: Systems Manager Session Manager** <br>&emsp; + Kết nối tới EC2 ở public và private subnet mà không cần SSH key hay mở port 22 <br>&emsp; + Quản lý session log <br>&emsp; + Port forwarding <br>&emsp; + Dọn dẹp tài nguyên | 29/10/2026   | 29/10/2026      | <https://000058.awsfcaj.com/> |
| 6   | - **Lab 37: AWS CloudFormation** <br>&emsp; + Viết template cơ bản và tạo stack <br>&emsp; + CloudFormation nâng cao <br>&emsp; + Dọn dẹp tài nguyên | 30/10/2026   | 30/10/2026      | <https://000037.awsfcaj.com/> |

### Kết quả đạt được tuần 7:

* Dùng được Lambda để tự động bật/tắt EC2 theo tag, giúp giảm chi phí cho các máy chỉ cần chạy vài giờ mỗi ngày.
* Hiểu vai trò của tag trong việc tổ chức, lọc và theo dõi chi phí tài nguyên; tạo được Resource Group để quản lý các tài nguyên liên quan cùng lúc.
* Quản lý được nhiều máy chủ từ một chỗ bằng Systems Manager: vá hệ điều hành với Patch Manager và chạy lệnh hàng loạt với Run Command.
* Truy cập được EC2, kể cả máy trong private subnet, bằng Session Manager mà không cần mở port SSH; biết lưu session log và dùng port forwarding.
* Viết được CloudFormation template để tạo hạ tầng bằng code, thay cho thao tác thủ công trên Console.
