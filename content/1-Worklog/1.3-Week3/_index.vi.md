---
title: "Worklog Tuần 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Khởi tạo, kết nối và quản lý máy ảo EC2 bằng SSH và AWS Systems Manager Session Manager.
* Hiểu các loại ổ đĩa EBS, Snapshot, AMI và Elastic IP.
* Xây dựng kiến trúc sẵn sàng cao (High Availability) với Application Load Balancer (ALB) và Auto Scaling Group (ASG).

### Các công việc cần triển khai trong tuần này:
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Tìm hiểu Amazon EC2 cơ bản: Instance types, AMI, Key Pair, User Data <br> - **Thực hành:** Tạo EC2 instance trong Public Subnet và kết nối SSH | 12/10/2026 | 12/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Tìm hiểu các loại EBS volume (gp3, io2), Snapshot và Elastic IP <br> - **Thực hành:** Gắn thêm ổ EBS, mount trên Linux và tạo AMI | 13/10/2026 | 13/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Tìm hiểu AWS Systems Manager (Session Manager) để truy cập EC2 trong Private Subnet không cần SSH key <br> - **Thực hành:** Kết nối vào Private EC2 qua Session Manager | 14/10/2026 | 14/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Tìm hiểu Elastic Load Balancing (ALB, NLB) & Target Group <br> - **Thực hành:** Triển khai ứng dụng web mẫu phía sau Application Load Balancer | 15/10/2026 | 15/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Tìm hiểu Auto Scaling Group (Launch Template, Scaling Policy) <br> - **Thực hành:** Cấu hình ASG kết hợp ALB và kiểm thử tải (stress test) để xem tự động mở rộng | 16/10/2026 | 16/10/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 3:

* Khởi tạo và quản lý thành thạo EC2, ổ đĩa EBS, Snapshot và tạo AMI tùy chỉnh.
* Truy cập an toàn vào EC2 trong Private Subnet không cần mở port 22 nhờ SSM Session Manager.
* Triển khai thành công tầng web chịu lỗi cao kết hợp Application Load Balancer và Auto Scaling Group.
