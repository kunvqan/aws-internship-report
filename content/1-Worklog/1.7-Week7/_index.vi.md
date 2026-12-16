---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Giám sát tài nguyên AWS bằng Amazon CloudWatch Metrics, Logs, Dashboard và Alarm.
* Tự động hóa phản hồi theo sự kiện với Amazon EventBridge.
* Định nghĩa và khởi tạo hạ tầng AWS bằng mã (IaC) với AWS CloudFormation.

### Các công việc cần triển khai trong tuần này:
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Tìm hiểu Amazon CloudWatch Metrics, Custom Metrics và Dashboard <br> - **Thực hành:** Tạo CloudWatch Alarm gửi thông báo qua SNS email khi vượt ngưỡng | 09/11/2026 | 09/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Tìm hiểu CloudWatch Logs & CloudWatch Agent trên EC2 <br> - **Thực hành:** Cài CloudWatch Agent để đẩy log ứng dụng và chỉ số RAM lên CloudWatch | 10/11/2026 | 10/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Tìm hiểu Amazon EventBridge (Rule, Schedule, Event Bus) <br> - **Thực hành:** Tạo rule EventBridge bắt sự kiện thay đổi trạng thái EC2 | 11/11/2026 | 11/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Tìm hiểu khái niệm Infrastructure as Code (IaC) & cú pháp YAML của AWS CloudFormation <br> - **Thực hành:** Viết template CloudFormation dựng VPC và EC2 instance | 12/11/2026 | 12/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Tìm hiểu CloudFormation Stack, Drift Detection và Stack Set <br> - Tham khảo tổng quan AWS CDK / Terraform cho quy trình IaC hiện đại | 13/11/2026 | 13/11/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 7:

* Xây dựng được Dashboard và Alarm trên CloudWatch để giám sát CPU, RAM và log theo thời gian thực.
* Tự động hóa cảnh báo vận hành bằng EventBridge và SNS.
* Khởi tạo và xóa bỏ môi trường AWS đồng bộ, sạch sẽ thông qua CloudFormation template.
