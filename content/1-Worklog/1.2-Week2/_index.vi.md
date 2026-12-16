---
title: "Worklog Tuần 2"
date: 2026-10-09
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Nắm vững kiến thức mạng trên AWS: phân chia CIDR block, Public/Private Subnet, Internet Gateway, Route Table, Security Group và Network ACL.
* Tự tay thiết kế và triển khai kiến trúc VPC đa vùng sẵn sàng (Multi-AZ) tại `us-east-1` cho các máy chủ Linux và Windows.

### Các công việc triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Học cách chia dải IP CIDR trên AWS (hiểu 5 IP bị AWS giữ lại trong mỗi subnet) <br> - So sánh cơ chế Stateful của Security Group và Stateless của Network ACL | 05/10/2026 | 05/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - **Thực hành:** Tạo VPC tùy chỉnh **`Linux-vpc`** (`10.0.0.0/16`) tại `us-east-1` gồm 2 Public Subnet (`10.0.0.0/20`, `10.0.16.0/20`) và 2 Private Subnet (`10.0.128.0/20`, `10.0.144.0/20`) trên `us-east-1a` & `us-east-1b` | 06/10/2026 | 06/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - **Thực hành:** Tạo VPC tùy chỉnh **`Windows-vpc`** (`10.0.0.0/16`) với cấu trúc tương tự gồm 2 Public + 2 Private Subnet trên 2 Availability Zones | 07/10/2026 | 07/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Gắn Internet Gateway, cấu hình Route Table cho từng tầng mạng và thiết lập luật tường lửa `Linux-SG`, `Windows-SG` | 08/10/2026 | 08/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Kiểm thử kết nối mạng giữa các subnet công khai/riêng tư và tổng hợp sơ đồ mạng | 09/10/2026 | 09/10/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 2:

* Triển khai hoàn chỉnh 2 VPC Multi-AZ (`Linux-vpc` và `Windows-vpc`) tại `us-east-1` với tổng cộng 14 subnet và 9 route table (cùng VPC mặc định).
* Thành thạo cấu hình Internet Gateway, định tuyến traffic và kiểm soát truy cập ở mức instance bằng Security Group.

![Danh sách VPC Multi-AZ (Linux-vpc & Windows-vpc) tại us-east-1](/images/aws-evidence/vpc-us-east-1.png)
