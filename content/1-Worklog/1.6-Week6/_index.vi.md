---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Triển khai và quản trị cơ sở dữ liệu quan hệ với Amazon RDS (Multi-AZ, Read Replica, Backup tự động).
* Hiểu cách thiết kế dữ liệu NoSQL trên Amazon DynamoDB (Partition Key, Sort Key, GSI/LSI).
* Tăng tốc độ đọc dữ liệu bằng bộ nhớ đệm Amazon ElastiCache (Redis).

### Các công việc cần triển khai trong tuần này:
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Tìm hiểu Amazon RDS, DB Subnet Group và Parameter Group <br> - **Thực hành:** Khởi tạo RDS MySQL/PostgreSQL trong Private Subnet và kết nối từ EC2 | 02/11/2026 | 02/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Tìm hiểu RDS Multi-AZ (sẵn sàng cao) và Read Replica (mở rộng đọc) & Snapshot <br> - **Thực hành:** Kiểm thử chuyển đổi dự phòng Multi-AZ và tạo Read Replica | 03/11/2026 | 03/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Tìm hiểu kiến trúc Amazon Aurora & Aurora Serverless <br> - Ôn tập phương án di chuyển cơ sở dữ liệu với AWS DMS | 04/11/2026 | 04/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Tìm hiểu Amazon DynamoDB: Table, Item, Partition/Sort Key, RCU/WCU, GSI <br> - **Thực hành:** Tạo bảng DynamoDB và thao tác CRUD qua AWS CLI / SDK | 05/11/2026 | 05/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Tìm hiểu Amazon ElastiCache (Redis) cho caching & lưu session <br> - Tổng kết tiêu chí chọn CSDL phù hợp (RDS vs DynamoDB vs ElastiCache) | 06/11/2026 | 06/11/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 6:

* Triển khai an toàn Amazon RDS trong Private Subnet kèm sao lưu tự động.
* Phân biệt rõ mục đích của Multi-AZ (chịu lỗi) và Read Replica (tăng tải đọc).
* Thiết kế và truy vấn bảng NoSQL trên DynamoDB với khóa chính và Global Secondary Index.
