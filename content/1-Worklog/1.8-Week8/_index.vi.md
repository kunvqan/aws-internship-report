---
title: "Worklog Tuần 8"
date: 2026-11-20
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Tìm hiểu kiến trúc Serverless và hướng sự kiện (event-driven) với AWS Lambda, Function URLs, API Gateway, Amazon SNS và Amazon SQS.
* Phối hợp cùng nhóm nghiên cứu, biên soạn và đăng tải các bài viết kỹ thuật lên cộng đồng AWS Study Group.

### Các công việc triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Tìm hiểu cơ chế thực thi của AWS Lambda (cold start, concurrency, IAM execution role và ghi log lên CloudWatch Logs) | 16/11/2026 | 16/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - **Thực hành:** Triển khai và kiểm thử endpoint HTTP bằng Lambda Function URL sử dụng execution role riêng (`http-function-url-tutorial-role`) | 17/11/2026 | 17/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - **Thực hành:** Tìm hiểu cơ chế xử lý bất đồng bộ với **Amazon SNS** (pub/sub) và **Amazon SQS** (hàng đợi tin nhắn) tại `ap-southeast-1` | 18/11/2026 | 18/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Phối hợp nhóm biên soạn và rà soát **Blog 1** (*Amazon RDS Multi-AZ vs. Read Replicas*) đăng trên AWS Study Group | 19/11/2026 | 19/11/2026 | [Blog 1](../../3-blogsposted/3.1-blog1/) |
| 5 | - Phối hợp nhóm biên soạn và rà soát **Blog 2** (*Tự động tạo Thumbnail khi upload ảnh lên S3 bằng S3 Event Notifications và AWS Lambda*) | 20/11/2026 | 20/11/2026 | [Blog 2](../../3-blogsposted/3.2-blog2/) |

### Kết quả đạt được tuần 8:

* Nắm vững cách xây dựng dịch vụ không máy chủ với Lambda Function URLs và kết hợp SNS/SQS để tách rời các thành phần hệ thống.
* Hoàn thành cùng nhóm 2 bài blog kỹ thuật chuyên sâu đăng tải trên cộng đồng AWS Study Group.
