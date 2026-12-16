---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Xây dựng hàm xử lý theo sự kiện với AWS Lambda.
* Tạo REST/HTTP API cho backend serverless bằng Amazon API Gateway.
* Tách rời và kết nối các thành phần hệ thống tin cậy với Amazon SQS, SNS và Step Functions.

### Các công việc cần triển khai trong tuần này:
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Tìm hiểu kiến trúc Serverless & AWS Lambda (Execution Role, Trigger, Cold Start, Layer) <br> - **Thực hành:** Viết hàm Lambda (Python/Node.js) tự chạy khi có file upload lên S3 | 16/11/2026 | 16/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Tìm hiểu Amazon API Gateway (REST API vs HTTP API, CORS, Authorizer) <br> - **Thực hành:** Xây dựng API CRUD serverless kết nối API Gateway + Lambda + DynamoDB | 17/11/2026 | 17/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Tìm hiểu Amazon SQS (Standard vs FIFO, Dead-Letter Queue) & Amazon SNS (Pub/Sub) <br> - **Thực hành:** Triển khai mô hình Fan-out (SNS -> SQS -> Lambda) | 18/11/2026 | 18/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Tìm hiểu AWS Step Functions để điều phối quy trình xử lý <br> - **Thực hành:** Thiết kế state machine nối nhiều hàm Lambda | 19/11/2026 | 19/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Tìm hiểu Amazon Cognito cho xác thực người dùng trong ứng dụng serverless <br> - Kiểm thử và debug log hàm Lambda trên CloudWatch | 20/11/2026 | 20/11/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 8:

* Xây dựng hoàn chỉnh API CRUD theo kiến trúc Serverless với API Gateway, Lambda và DynamoDB.
* Áp dụng xử lý bất đồng bộ bằng SQS, SNS và Dead-Letter Queue.
* Điều phối được chuỗi xử lý nhiều bước bằng AWS Step Functions.
