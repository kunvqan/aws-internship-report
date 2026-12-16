---
title: "Worklog Tuần 9"
date: 2026-11-27
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Tìm hiểu quản trị máy chủ an toàn với AWS Systems Manager (SSM) Session Manager và giám sát hệ thống bằng CloudWatch, AWS X-Ray.
* Khám phá dịch vụ phân tích dữ liệu serverless (AWS Glue & Amazon Athena) và hoàn tất bài Blog 3 cùng nhóm.

### Các công việc triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Học kiến trúc **AWS Systems Manager (SSM)**: SSM Agent, Fleet Manager, Session Manager và Parameter Store | 23/11/2026 | 23/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Tìm hiểu **Amazon CloudWatch** (Metrics, Logs, Alarms), **AWS X-Ray** (`Default` group) và **Amazon EventBridge** (`default` event bus) | 24/11/2026 | 24/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - **Thực hành:** Khám phá **AWS Glue** (Data Catalog / Crawler ETL) và **Amazon Athena** (`primary` workgroup) phục vụ truy vấn dữ liệu trên S3 | 25/11/2026 | 25/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Phối hợp nhóm biên soạn và hoàn thiện **Blog 3** (*Kiến trúc AWS Serverless: Xây dựng ứng dụng Web với AWS Lambda, API Gateway và DynamoDB*) | 26/11/2026 | 26/11/2026 | [Blog 3](../../3-blogsposted/3.3-blog3/) |
| 5 | - Đăng tải Blog 3 lên cộng đồng AWS Study Group và ôn tập kiến thức Container (Docker, ECR, ECS Fargate) | 27/11/2026 | 27/11/2026 | [Blog 3](../../3-blogsposted/3.3-blog3/) |

### Kết quả đạt được tuần 9:

* Nắm rõ cách dùng AWS Systems Manager để quản trị EC2 an toàn không cần mở cổng SSH hay dựng bastion host.
* Hiểu quy trình xử lý dữ liệu bằng AWS Glue và Athena (tạo nền tảng cho luồng phân tích trong dự án *S3 Data Lifecycle Advisor* của nhóm) và hoàn thành trọn bộ 3 bài blog nhóm.
