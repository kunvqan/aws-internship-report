---
title: "Worklog Tuần 11"
date: 2026-12-11
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Xây dựng và kiểm thử đơn vị (Unit Tests) phần **Backend / Rule Engine** cho dự án **S3 Data Lifecycle Advisor** (`normalize_evidence`, `evaluate_rules`, `decision_policy.py`, `lifecycle_merge.py`) và viết **Workshop Phần 2**.
* Triển khai và vận hành máy chủ ứng dụng thực tế (`adspbooking-prod`) trên Amazon EC2 tại `ap-southeast-1` kèm Elastic IP cố định.

### Các công việc triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - **Thực hành:** Khởi tạo máy chủ EC2 **`adspbooking-prod`** (`t3.small`, `ap-southeast-1a`, key pair `adspbooking`) kèm **Elastic IP** cố định và Security Group | 07/12/2026 | 07/12/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Phát triển **Deterministic Rule Engine** (`domain/decision_policy.py`, `policies/`) kiểm tra ngưỡng `128 KiB`, thời gian lưu tối thiểu, Object Lock/Legal Hold, noncurrent versions và multipart uploads | 08/12/2026 | 08/12/2026 | [Workshop Phần 2](../../5-workshop/5.4-part2-rule-engine/) |
| 3 | - Xây dựng **Lifecycle Merge/Diff** (`domain/lifecycle_merge.py`) phát hiện xung đột `TRANSITION_CONFLICT` mà không ghi đè rule cũ, cùng 2 Lambda handler `normalize_evidence` và `evaluate_rules` | 09/12/2026 | 09/12/2026 | [Workshop Phần 2](../../5-workshop/5.4-part2-rule-engine/) |
| 4 | - Viết và chạy bộ kiểm thử `pytest` / `unittest` cho các trường hợp biên (object 4 KB, Object Lock, xung đột rule, lọc prompt injection) và kiểm thử trực tiếp 2 Lambda trên AWS Console | 10/12/2026 | 10/12/2026 | [Workshop Phần 2](../../5-workshop/5.4-part2-rule-engine/) |
| 5 | - Biên soạn tài liệu song ngữ **Workshop Phần 2 – Rule Engine & Lifecycle Policy Gate** (`EN/VI`) kèm hướng dẫn đóng gói zip, test event và ảnh kết quả chạy Lambda | 11/12/2026 | 11/12/2026 | [Workshop Phần 2](../../5-workshop/5.4-part2-rule-engine/) |

### Kết quả đạt được tuần 11:

* Hoàn thiện trọn vẹn Deterministic Rule Engine, Lifecycle Merge/Diff, 2 hàm AWS Lambda (`normalize_evidence`, `evaluate_rules`) và bài viết Workshop Phần 2 song ngữ cho nhóm `5ChangLinhNguLam`.
* Triển khai và vận hành ổn định máy chủ `adspbooking-prod` (`t3.small`, Elastic IP) tại region Singapore (`ap-southeast-1`).

![Các máy chủ EC2 đang hoạt động (adspbooking-prod & discuss-backend) tại ap-southeast-1](/images/aws-evidence/ec2-instances-sg.png)
