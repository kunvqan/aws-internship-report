---
title: "Worklog Tuần 3"
date: 2026-10-16
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Hiểu các dòng máy chủ Amazon EC2, mô hình tính phí, quản lý Key Pair, User Data và các loại ổ đĩa EBS (`gp3`).
* Thực hành khởi tạo EC2 Linux/Windows, gắn IAM Instance Profile và tạo AMI cùng EBS Snapshot phục vụ sao lưu và khôi phục.

### Các công việc triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Nghiên cứu vòng đời EC2, cách chọn cấu hình (dòng `t3`) và kết nối SSH/RDP bằng Key Pair | 12/10/2026 | 12/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - **Thực hành:** Khởi tạo các máy chủ EC2 Linux và Windows trong `Linux-vpc` và `Windows-vpc` kèm Security Group tương ứng | 13/10/2026 | 13/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - **Thực hành:** Gắn IAM Role & Instance Profile (`Windows-instance`) cho EC2 để cấp quyền gọi dịch vụ AWS mà không cần lưu cứng Access Key | 14/10/2026 | 14/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - **Thực hành:** Đóng gói AMI tùy chỉnh (`ami-05d394913431d12cc`) và tạo 2 bản EBS Snapshot dung lượng 30 GiB (`snap-0eabc8104dac7054e`, `snap-040a50345f625e84a`) để kiểm thử sao lưu/khôi phục | 15/10/2026 | 15/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Tìm hiểu Elastic Load Balancing (ALB/NLB), Auto Scaling Group và dọn dẹp các EC2 lab không còn dùng để tiết kiệm credit | 16/10/2026 | 16/10/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 3:

* Triển khai và quản trị thành thạo cả máy chủ EC2 Linux lẫn Windows theo đúng nguyên tắc bảo mật dùng IAM Instance Profile.
* Thực hành tạo AMI và EBS Snapshot cho kịch bản Disaster Recovery, đồng thời rèn thói quen dọn tài nguyên thừa sau mỗi bài lab.

![EBS Snapshots tạo từ quá trình đóng gói AMI tại us-east-1](/images/aws-evidence/ec2-ebs-snapshots.png)
