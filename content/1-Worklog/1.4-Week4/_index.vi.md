---
title: "Worklog Tuần 4"
date: 2026-10-23
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Nắm vững các lớp lưu trữ Amazon S3, Versioning, Lifecycle Policy, S3 Storage Lens và nhân bản dữ liệu liên vùng Cross-Region Replication (CRR).
* Hiểu cách phân phối nội dung toàn cầu qua Amazon CloudFront kết hợp Origin Access Control (OAC) để bảo vệ S3 bucket riêng tư.

### Các công việc triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Học về độ bền dữ liệu của S3 (11 số 9), các lớp lưu trữ (Standard, IA, Intelligent-Tiering, Glacier) và nguyên tắc Block Public Access | 19/10/2026 | 19/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - **Thực hành:** Tạo S3 bucket (`aws-first-cloud-ai-journey-2808`), bật Versioning và cấu hình Bucket Policy cùng Lifecycle rule | 20/10/2026 | 20/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - **Thực hành:** Thiết lập **S3 Cross-Region Replication (CRR)** với IAM role riêng `s3crr_role_for_aws-first-cloud-ai-journey-2808` và policy phân quyền tối thiểu | 21/10/2026 | 21/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - **Thực hành:** Cấu hình **Amazon CloudFront** cùng **Origin Access Control (OAC)** (`E1K4C5G0KPDYZ9`) để phân phối nội dung tĩnh qua HTTPS mà vẫn giữ S3 ở chế độ private | 22/10/2026 | 22/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Xem chỉ số lưu trữ trên S3 Storage Lens (`default-account-dashboard`) và dọn dẹp các bucket thử nghiệm | 23/10/2026 | 23/10/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 4:

* Triển khai thành công cơ chế nhân bản dữ liệu S3 Cross-Region Replication với quyền IAM tách biệt phục vụ dự phòng thảm họa.
* Nắm rõ cách kết hợp CloudFront OAC với S3 để tăng tốc độ tải trang và ngăn chặn truy cập công khai trực tiếp vào bucket.
