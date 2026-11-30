---
title: "Worklog Tuần 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Tìm ra các phần kiến thức còn yếu thông qua luyện câu hỏi.
* Rèn kỹ năng thực hành với AWS IAM.
* Xây dựng nền tảng kiến thức về mạng (networking) trên AWS.

### Các công việc trong tuần:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - Luyện câu hỏi Cloud Practitioner, ghi lại các chủ đề còn sai nhiều để ôn lại <br> - **Lab 01: Tạo tài khoản AWS & Free Tier** <br>&emsp; + Tìm hiểu Free Tier 2026: Free plan và Paid plan, credit $100 + $100 <br>&emsp; + Tạo tài khoản, bật MFA cho root user <br>&emsp; + Tạo admin user để dùng hằng ngày thay cho root <br>&emsp; + Các dịch vụ nên tránh khi dùng Free plan | 28/09/2026   | 28/09/2026      | <https://skillbuilder.aws/> <br> <https://000001.awsfcaj.com/> |
| 3   | - **Tham dự sự kiện AWS Cloud & AI Day 2026: HCMC Watch Party** (09:00 – 17:00, tầng 36 toà nhà Bitexco) <br>&emsp; + Xem keynote phát trực tiếp từ Hà Nội <br>&emsp; + Chủ đề: agentic AI, nền tảng dữ liệu, hiện đại hoá trên cloud <br>&emsp; + Thảo luận về AI agent, tối ưu chi phí và networking | 29/09/2026   | 29/09/2026      | [Event 1](../../4-eventparticipated/4.1-event1/) |
| 4   | - **Lab 07: Quản lý chi phí với AWS Budgets** <br>&emsp; + Tạo Cost Budget <br>&emsp; + Tạo Usage Budget <br>&emsp; + Tạo RI Budget và Savings Plans Budget <br>&emsp; + Dọn dẹp tài nguyên | 30/09/2026   | 30/09/2026      | <https://000007.awsfcaj.com/> |
| 5   | - **Lab 02: Quản lý quyền truy cập với AWS IAM** <br>&emsp; + Tạo IAM Group và IAM User, gán policy cho group <br>&emsp; + Tạo IAM Role <br>&emsp; + Switch Role để nhận quyền tạm thời <br>&emsp; + Dọn dẹp tài nguyên | 01/10/2026   | 01/10/2026      | <https://000002.awsfcaj.com/> |
| 6   | - Đọc lý thuyết về mạng trên AWS để chuẩn bị cho lab VPC tuần sau: <br>&emsp; + VPC, Subnet (public/private) <br>&emsp; + Internet Gateway, Route Table <br>&emsp; + Security Group, Network ACL | 02/10/2026   | 02/10/2026      | <https://000003.awsfcaj.com/> |

### Kết quả đạt được tuần 3:

* Xác định được các chủ đề còn yếu qua luyện đề và lên kế hoạch ôn lại.
* Tạo và bảo mật tài khoản AWS: bật MFA cho root user, dùng admin user thay cho root, hiểu cách dùng Free Tier để tránh phát sinh chi phí.
* Tham dự AWS Cloud & AI Day 2026 Watch Party: hiểu rằng đưa AI vào vận hành cần kiểm thử, giám sát, dữ liệu tốt, và phải tính chi phí ngay từ khâu thiết kế.
* Thiết lập được AWS Budgets và phân biệt được 4 loại budget: Cost, Usage, RI và Savings Plans; nhận cảnh báo khi chi phí vượt ngưỡng.
* Thực hành IAM:
  * Tổ chức user theo group và cấp quyền qua policy gắn với group.
  * Dùng IAM Role và Switch Role để cấp quyền tạm thời thay vì gán quyền trực tiếp.
  * Hiểu và áp dụng nguyên tắc quyền tối thiểu (least privilege).
* Hiểu vai trò của các thành phần mạng cơ bản (VPC, subnet, Internet Gateway, route table, Security Group, Network ACL), làm nền tảng cho lab VPC ở tuần 4.
