---
title: "Worklog Tuần 11"
date: 2026-12-11
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Triển khai và vận hành máy chủ ứng dụng thực tế trên Amazon EC2 tại `ap-southeast-1` kèm Elastic IP cố định và cấu hình Security Group chặt chẽ.
* Thực hiện và hoàn thiện tài liệu cho bài Workshop thực hành của nhóm (*Đảm bảo truy cập Hybrid an toàn đến S3 bằng VPC Endpoint*).

### Các công việc triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - **Thực hành:** Khởi tạo máy chủ EC2 **`adspbooking-prod`** (`t3.small`, `ap-southeast-1a`, key pair `adspbooking`) và cấp phát/gắn địa chỉ **Elastic IP** cố định | 07/12/2026 | 07/12/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Cấu hình Security Group (`launch-wizard-1`), triển khai dịch vụ backend và kiểm thử độ ổn định khi truy cập từ bên ngoài | 08/12/2026 | 08/12/2026 |  |
| 3 | - Phối hợp nhóm thực hiện **Workshop**: dựng mô hình VPC Cloud & VPC On-Premise và kiểm thử **S3 Gateway VPC Endpoint** | 09/12/2026 | 09/12/2026 | [Workshop](../../5-workshop/) |
| 4 | - Tiếp tục **Workshop**: cấu hình **S3 Interface VPC Endpoint**, giả lập DNS nội bộ bằng Route 53 và kiểm thử **VPC Endpoint Policies** | 10/12/2026 | 10/12/2026 | [Workshop](../../5-workshop/) |
| 5 | - Kiểm tra quy trình dọn dẹp tài nguyên (Clean up) và rà soát tài liệu hướng dẫn song ngữ Anh – Việt của Workshop | 11/12/2026 | 11/12/2026 | [Workshop](../../5-workshop/) |

### Kết quả đạt được tuần 11:

* Triển khai và vận hành ổn định máy chủ `adspbooking-prod` (`t3.small`, có Elastic IP) tại region Singapore (`ap-southeast-1`).
* Hoàn thành trọn bộ bài Workshop mạng Hybrid truy cập S3 an toàn qua AWS PrivateLink cùng nhóm.

![Các máy chủ EC2 đang hoạt động (adspbooking-prod & discuss-backend) tại ap-southeast-1](/images/aws-evidence/ec2-instances-sg.png)
