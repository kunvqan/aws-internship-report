---
title: "Worklog Tuần 5"
date: 2026-10-30
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Làm chủ AWS Identity and Access Management (IAM): Roles, Trust Relationships, Service-Linked Roles và Customer-Managed Policies theo nguyên tắc đặc quyền tối thiểu (Least Privilege).
* Tìm hiểu mã hóa dữ liệu và quản lý thông tin bí mật với AWS KMS và AWS Secrets Manager.

### Các công việc triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Tìm hiểu cơ chế đánh giá IAM Policy (Explicit Deny > Allow > Implicit Deny), cấu trúc JSON policy và cấp chứng chỉ tạm thời qua AWS STS | 26/10/2026 | 26/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - **Thực hành:** Rà soát và cấu hình các IAM Role cho từng dịch vụ (`Windows-instance`, `s3crr_role_for_aws-first-cloud-ai-journey-2808`, `http-function-url-tutorial-role`) cùng các service-linked role (RDS, Resource Explorer, Support, Trusted Advisor) | 27/10/2026 | 27/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - **Thực hành:** Tạo và giới hạn phạm vi cho Customer-Managed Policies (quyền thực thi cơ bản cho Lambda và quyền nhân bản cho S3 CRR) | 28/10/2026 | 28/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Nghiên cứu mã hóa dữ liệu lúc nghỉ và lúc truyền với **AWS KMS** cùng **AWS Secrets Manager** để quản lý và xoay vòng thông tin đăng nhập database | 29/10/2026 | 29/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Kiểm tra trạng thái bảo mật IAM (xác nhận Root MFA đang bật, không có Root access key, không tồn tại IAM user thừa) | 30/10/2026 | 30/10/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 5:

* Áp dụng thành công nguyên tắc đặc quyền tối thiểu bằng IAM Roles và Customer-Managed Policies thay vì dùng khóa truy cập cố định.
* Đảm bảo trạng thái bảo mật tài khoản sạch sẽ và nắm vững vai trò của AWS KMS, Secrets Manager trong việc bảo vệ dữ liệu nhạy cảm.

![Danh sách IAM Roles đang sử dụng trong tài khoản AWS](/images/aws-evidence/iam-roles.png)
