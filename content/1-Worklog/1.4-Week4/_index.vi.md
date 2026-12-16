---
title: "Worklog Tuần 4"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Nắm vững các lớp lưu trữ Amazon S3, Bucket Policy, Versioning và Lifecycle Rules.
* Lưu trữ website tĩnh trên S3 và tăng tốc phân phối toàn cầu qua Amazon CloudFront.
* So sánh S3, EBS và Amazon EFS cho từng loại bài toán lưu trữ.

### Các công việc cần triển khai trong tuần này:
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Tìm hiểu Amazon S3: Bucket, Object, các lớp lưu trữ (Storage Classes), Versioning <br> - **Thực hành:** Tạo S3 bucket và thao tác file qua Console & AWS CLI | 19/10/2026 | 19/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Tìm hiểu bảo mật S3 (Bucket Policy, Block Public Access, Pre-signed URL) & Lifecycle Rules <br> - **Thực hành:** Cấu hình chuyển dữ liệu sang Glacier và tạo Pre-signed URL | 20/10/2026 | 20/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Tìm hiểu S3 Static Website Hosting & Cross-Region Replication (CRR) <br> - **Thực hành:** Triển khai trang web tĩnh trên S3 | 21/10/2026 | 21/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Tìm hiểu Amazon CloudFront (CDN, Edge Location, Origin Access Control - OAC) <br> - **Thực hành:** Kết nối CloudFront với S3 qua OAC để phân phối web an toàn | 22/10/2026 | 22/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Tìm hiểu Amazon EFS (lưu trữ chia sẻ NFS đa AZ) <br> - **Thực hành:** Tạo EFS và mount đồng thời vào hai EC2 instance | 23/10/2026 | 23/10/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 4:

* Cấu hình thành thạo S3 Versioning, Lifecycle và chia sẻ file an toàn bằng Pre-signed URL.
* Triển khai website tĩnh trên S3 kết hợp CloudFront dùng Origin Access Control (OAC) mà vẫn giữ bucket ở trạng thái private.
* Mount thành công Amazon EFS dùng chung giữa nhiều EC2 instance ở các Availability Zone khác nhau.
