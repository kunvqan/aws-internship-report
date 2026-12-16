---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Áp dụng nguyên tắc quyền tối thiểu (Least Privilege) với IAM User, Group, Role và JSON Policy.
* Bảo vệ dữ liệu và thông tin nhạy cảm bằng AWS KMS và AWS Secrets Manager.
* Theo dõi nhật ký API với AWS CloudTrail và bảo vệ ứng dụng web với AWS WAF.

### Các công việc cần triển khai trong tuần này:
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Tìm hiểu sâu về AWS IAM: User, Group, Role, Identity-based vs Resource-based Policy <br> - **Thực hành:** Tạo nhóm IAM và viết JSON policy theo nguyên tắc quyền tối thiểu | 26/10/2026 | 26/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Tìm hiểu IAM Role cho EC2/Lambda & Cross-Account Access <br> - **Thực hành:** Gắn IAM Role cho EC2 để truy cập S3 không cần lưu Access Key | 27/10/2026 | 27/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Tìm hiểu AWS KMS (mã hóa khóa đối xứng/bất đối xứng) & Secrets Manager <br> - **Thực hành:** Mã hóa S3/EBS bằng Customer Managed Key và lưu mật khẩu DB trong Secrets Manager | 28/10/2026 | 28/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Tìm hiểu AWS CloudTrail & AWS Config phục vụ kiểm toán và tuân thủ <br> - **Thực hành:** Bật CloudTrail và tra cứu lịch sử sự kiện API | 29/10/2026 | 29/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Tìm hiểu AWS WAF, AWS Shield và Amazon GuardDuty <br> - **Thực hành:** Tạo Web ACL trên AWS WAF để chặn SQL Injection và giới hạn tần suất request vào ALB | 30/10/2026 | 30/10/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 5:

* Loại bỏ việc lưu cứng Access Key trên EC2 bằng cách sử dụng IAM Role.
* Cấu hình mã hóa dữ liệu bằng AWS KMS và quản lý bí mật tự động với Secrets Manager.
* Thiết lập kiểm toán với CloudTrail và cấu hình rule AWS WAF bảo vệ ứng dụng web.
