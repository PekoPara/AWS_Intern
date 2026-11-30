---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Hiểu Docker và container hoá (containerization).
* Thực hành điều phối container (container orchestration) với Amazon ECS.
* Tìm hiểu cách triển khai container theo mô hình serverless.
* Học Infrastructure as Code với AWS CDK.
* Rèn kỹ năng nền tảng về CI/CD.

### Các công việc trong tuần:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - **Lab 15: Triển khai ứng dụng trên Docker** <br>&emsp; + Chạy ứng dụng trên máy local <br>&emsp; + Tạo RDS instance, cấu hình EC2 <br>&emsp; + Triển khai bằng Docker image và bằng Docker Compose <br>&emsp; + Push image lên registry <br>&emsp; + Dọn dẹp tài nguyên | 02/11/2026   | 02/11/2026      | <https://000015.awsfcaj.com/> |
| 3   | - **Lab 16: Triển khai ứng dụng trên Amazon ECS** <br>&emsp; + Đăng ký namespace trong AWS Cloud Map <br>&emsp; + Tạo ECS Cluster và Task Definition <br>&emsp; + Cấu hình Application Load Balancer, tạo ECS Service <br>&emsp; + Kiểm tra kết quả và dọn dẹp tài nguyên | 03/11/2026   | 03/11/2026      | <https://000016.awsfcaj.com/> |
| 4   | - **Lab 67: Chuyển ứng dụng monolith sang microservices với Docker, ECS và AWS Fargate** <br>&emsp; + Container hoá ứng dụng monolith <br>&emsp; + Triển khai container bằng AWS Fargate (không cần quản lý server) <br>&emsp; + Cấu hình ALB và ECS Service <br>&emsp; + Tách thành các microservice chạy trên Fargate <br>&emsp; + Dọn dẹp tài nguyên | 04/11/2026   | 04/11/2026      | <https://000067.awsfcaj.com/> |
| 5   | - **Lab 38: AWS CDK cơ bản** <br>&emsp; + Tìm hiểu CDK và quan hệ với CloudFormation <br>&emsp; + Tạo CDK template và deploy <br>&emsp; + Cập nhật CDK template <br>&emsp; + Dọn dẹp tài nguyên | 05/11/2026   | 05/11/2026      | <https://000038.awsfcaj.com/> |
| 6   | - **Lab 17: CI/CD cho ứng dụng trên Amazon ECS** <br>&emsp; + Dựng pipeline CI/CD với GitLab, GitHub Actions và AWS CodeBuild <br>&emsp; + Giám sát ứng dụng với Container Insights (CloudWatch) <br>&emsp; + Định tuyến log với FireLens <br>&emsp; + Dọn dẹp tài nguyên | 06/11/2026   | 06/11/2026      | <https://000017.awsfcaj.com/> |

### Kết quả đạt được tuần 8:

* Hiểu container là gì và lợi ích so với máy ảo; đóng gói và chạy được ứng dụng bằng Docker và Docker Compose, push được image lên registry.
* Triển khai được ứng dụng trên Amazon ECS: cluster, task definition, service, Load Balancer và service discovery với Cloud Map.
* Chạy được container trên AWS Fargate mà không cần quản lý EC2, và tách được ứng dụng monolith thành các microservice.
* Viết được hạ tầng bằng code với AWS CDK, hiểu CDK sinh ra CloudFormation template ở phía sau.
* Dựng được pipeline CI/CD tự động build và deploy lên ECS, kèm giám sát bằng Container Insights và thu thập log bằng FireLens.
