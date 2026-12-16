---
title: "Worklog Tuần 7"
date: 2026-11-13
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Triển khai ứng dụng web hoàn chỉnh trên Amazon Lightsail kết nối tới cơ sở dữ liệu MySQL quản lý riêng biệt.
* Kích hoạt AWS Resource Explorer để quản lý tài nguyên đa vùng và phân tích báo cáo chi phí hàng tháng trong Billing & Cost Management.

### Các công việc triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - **Thực hành:** Khởi tạo instance **`Workshop-WordPress`** trên Amazon Lightsail (`ap-southeast-1a`, 512 MB RAM, 2 vCPUs, 20 GB SSD) | 09/11/2026 | 09/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Kết nối `Workshop-WordPress` tới `Workshop-DB-Instance` (MySQL 8.4) để tách biệt tầng ứng dụng web khỏi tầng cơ sở dữ liệu | 10/11/2026 | 10/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - **Thực hành:** Bật **AWS Resource Explorer** cho `ap-southeast-1` (42 tài nguyên) và `us-east-1` / Global (116 tài nguyên) để tra cứu tài nguyên tập trung đa region | 11/11/2026 | 11/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Phân tích báo cáo Billing & Cost Management (so sánh mức tiêu thụ credit tháng 10 và tháng 11 trên Lightsail, Aurora Serverless v2 và EBS snapshot) | 12/11/2026 | 12/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Dừng (Stop) `Workshop-WordPress` sau khi kiểm thử xong và tìm hiểu kiến thức nền tảng về AWS CloudFormation (IaC) | 13/11/2026 | 13/11/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 7:

* Hoàn thiện mô hình tách tầng Web (`Workshop-WordPress`) và Database (`Workshop-DB-Instance`) trên Amazon Lightsail.
* Thiết lập AWS Resource Explorer giúp rà soát nhanh toàn bộ tài nguyên đang chạy trên nhiều region, tránh phát sinh chi phí ngoài ý muốn.

![Amazon Lightsail Instance (Workshop-WordPress) tại ap-southeast-1](/images/aws-evidence/lightsail-instances.png)
