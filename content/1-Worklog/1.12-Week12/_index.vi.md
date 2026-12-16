---
title: "Worklog Tuần 12"
date: 2026-12-18
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Triển khai thêm máy chủ backend (`discuss-backend`) tích hợp quản trị qua AWS Systems Manager (SSM) và kiểm tra bản sao lưu cơ sở dữ liệu tự động.
* Đánh giá tổng thể theo AWS Well-Architected Framework, hoàn thiện báo cáo thực tập song ngữ bằng Hugo và deploy tự động lên GitHub Pages.

### Các công việc triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Kiểm tra snapshot tự động của Aurora PostgreSQL Serverless v2 (`rds:database-2-2026-12-14-08-34`) và rà soát chi phí/credit còn lại (`$161.19`) | 14/12/2026 | 14/12/2026 |  |
| 2 | - Đối chiếu các hệ thống đã triển khai với 6 trụ cột của AWS Well-Architected Framework (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability) | 15/12/2026 | 15/12/2026 | <https://aws.amazon.com/architecture/well-architected/> |
| 3 | - **Thực hành:** Khởi tạo máy chủ **`discuss-backend`** (`t3.small`, `ap-southeast-1a`, Security Group `discuss-backend-sg`) và đăng ký thành **AWS Systems Manager (SSM) Managed Instance** | 16/12/2026 | 16/12/2026 |  |
| 4 | - Tổng hợp trọn bộ 7 mục báo cáo (Worklog, Proposal, Blogs, Sự kiện, Workshop, Tự đánh giá, Đóng góp ý kiến) song ngữ Anh – Việt trên nền tảng Hugo (`hugo-theme-learn`) | 17/12/2026 | 17/12/2026 |  |
| 5 | - Thiết lập CI/CD bằng GitHub Actions (`.github/workflows/hugo.yml`), deploy báo cáo lên GitHub Pages, kiểm tra toàn bộ liên kết/hình ảnh và nộp báo cáo cuối kỳ | 18/12/2026 | 18/12/2026 |  |

### Kết quả đạt được tuần 12:

* Triển khai thành công `discuss-backend` quản trị qua SSM và kiểm chứng tính toàn vẹn của bản sao lưu database cũng như cảnh báo ngân sách AWS.
* Hoàn thiện và xuất bản trang báo cáo thực tập song ngữ (Anh – Việt) hoàn chỉnh trên GitHub Pages với quy trình build/deploy tự động qua GitHub Actions.
