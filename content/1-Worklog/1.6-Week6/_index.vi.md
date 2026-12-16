---
title: "Worklog Tuần 6"
date: 2026-11-06
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Hiểu rõ các dịch vụ cơ sở dữ liệu quan hệ được quản lý trên AWS: Amazon RDS, Amazon Aurora Serverless v2 và Amazon Lightsail Managed Databases.
* Triển khai và kiểm thử thực tế cơ sở dữ liệu ở cả `ap-southeast-1` (Lightsail MySQL) và `us-east-1` (Aurora PostgreSQL Serverless v2).

### Các công việc triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - So sánh tự vận hành DB trên EC2 với Amazon RDS Multi-AZ, Read Replicas và Aurora Serverless v2 (tự co giãn theo ACU) | 02/11/2026 | 02/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - **Thực hành:** Khởi tạo **Amazon Lightsail Managed Database** (`Workshop-DB-Instance`, MySQL `8.4.11`, 40 GB SSD, tag `dbname -> dbWordPress`) tại `ap-southeast-1a` | 03/11/2026 | 03/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - **Thực hành:** Triển khai cluster **Amazon Aurora PostgreSQL Serverless v2** (`database-2`, engine `aurora-postgresql17`) kèm Writer instance `database-2-instance-1` tại `us-east-1` | 04/11/2026 | 04/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Tìm hiểu Parameter/Option Group, kiểm tra cơ chế sao lưu snapshot tự động và kiểm thử kết nối qua Security Group | 05/11/2026 | 05/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - So sánh chi phí thực tế giữa Lightsail (gói cố định theo tháng) và Aurora Serverless v2 (tính theo ACU-giờ), đồng thời ôn tập cơ bản về DynamoDB | 06/11/2026 | 06/11/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 6:

* Triển khai và kiểm thử thành công đồng thời Lightsail MySQL 8.4 (`Workshop-DB-Instance`) tại Singapore và Aurora PostgreSQL Serverless v2 (`database-2`) tại N. Virginia.
* Nắm vững sự khác biệt giữa High Availability (Multi-AZ) và Read Scaling (Read Replicas), làm nền tảng trực tiếp cho bài Blog kỹ thuật về RDS của nhóm.

![Cơ sở dữ liệu Amazon Lightsail Managed MySQL (Workshop-DB-Instance)](/images/aws-evidence/lightsail-databases.png)

![Cluster Amazon Aurora PostgreSQL Serverless v2 (database-2) tại us-east-1](/images/aws-evidence/rds-aurora-us-east-1.png)
