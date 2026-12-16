---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Hiểu cách hoạt động của Amazon VPC, dải địa chỉ CIDR, Public/Private Subnet và Route Table.
* Cấu hình Internet Gateway, NAT Gateway, Security Group và Network ACL.
* Thực hành xây dựng kiến trúc VPC nhiều tầng và kết nối giữa các VPC bằng VPC Peering.

### Các công việc cần triển khai trong tuần này:
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Cài đặt & cấu hình AWS CLI (Access Key, Secret Key, Region mặc định) <br> - Tìm hiểu Amazon VPC: CIDR, Subnet Public & Private, Availability Zones | 05/10/2026 | 05/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Tìm hiểu Route Table, Internet Gateway (IGW) và NAT Gateway <br> - **Thực hành:** Tạo VPC tùy chỉnh gồm Public/Private Subnet và cấu hình định tuyến | 06/10/2026 | 06/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - So sánh Security Group (stateful) và Network ACL (stateless) <br> - **Thực hành:** Cấu hình rule tường lửa cho tầng web và tầng database | 07/10/2026 | 07/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Tìm hiểu VPC Peering, Transit Gateway và VPC Endpoints (Gateway & Interface) <br> - **Thực hành:** Thiết lập VPC Peering giữa hai VPC và kiểm tra kết nối | 08/10/2026 | 08/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Tìm hiểu VPC Flow Logs & cách kiểm tra, gỡ lỗi kết nối mạng <br> - Tổng kết bài lab tuần 2 và dọn dẹp tài nguyên NAT Gateway để tránh phát sinh phí | 09/10/2026 | 09/10/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 2:

* Cài đặt và sử dụng thành thạo AWS CLI song song với AWS Management Console.
* Thiết kế và triển khai được VPC tùy chỉnh với Public/Private Subnet trải trên nhiều Availability Zone.
* Phân biệt rõ Security Group và NACL, đồng thời kết nối thành công các VPC qua VPC Peering.
