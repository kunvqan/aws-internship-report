---
title: "Worklog Tuần 12"
date: 2026-12-18
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Tích hợp và kiểm chứng 6 kịch bản demo end-to-end của luồng AWS Step Functions & Amazon Bedrock cùng nhóm `5ChangLinhNguLam`, đảm bảo không ghi/xóa trên source bucket và theo dõi đầy đủ trên CloudWatch Dashboard.
* Đánh giá tổng thể theo AWS Well-Architected Framework, hoàn thiện báo cáo thực tập song ngữ bằng Hugo và deploy tự động lên GitHub Pages.

### Các công việc triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Tích hợp đầu ra tầng Analytics (TV2) với Rule Engine (`normalize_evidence`, `evaluate_rules`), Amazon Bedrock Advisor, Step Functions và SNS; kiểm tra bản sao lưu Aurora tự động & trạng thái AWS Budgets | 14/12/2026 | 14/12/2026 | [Demo Evidence](../../5-workshop/5.7-demo-evidence/) |
| 2 | - Đối chiếu các kiến trúc lab và dự án với 6 trụ cột của AWS Well-Architected Framework (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability) | 15/12/2026 | 15/12/2026 | <https://aws.amazon.com/architecture/well-architected/> |
| 3 | - Kiểm chứng đầy đủ **6 kịch bản demo end-to-end** (`RECOMMEND`, `REJECT`, `ESCALATE`, `TRANSITION_CONFLICT`, `STALE` và an toàn production), xem CloudWatch Dashboard và kiểm tra `scripts/cleanup.py` | 16/12/2026 | 16/12/2026 | [Dọn dẹp tài nguyên](../../5-workshop/5.9-cleanup/) |
| 4 | - Tổng hợp trọn bộ 7 mục báo cáo (Worklog, Proposal, Blogs, Sự kiện, Workshop, Tự đánh giá, Đóng góp ý kiến) song ngữ Anh – Việt trên nền tảng Hugo (`hugo-theme-learn`) | 17/12/2026 | 17/12/2026 | <https://gohugo.io/documentation/> |
| 5 | - Thiết lập CI/CD bằng GitHub Actions (`.github/workflows/hugo.yml`), deploy báo cáo lên GitHub Pages, kiểm tra toàn bộ liên kết/hình ảnh và nộp báo cáo cuối kỳ <br> - **Sự kiện:** Tham dự *The Software Factory: What It Means for the Next Generation* tại Bitexco Financial Tower (19/12/2026) | 18/12/2026 | 19/12/2026 | [Event 2](../../4-eventparticipated/4.2-event2/) |

### Kết quả đạt được tuần 12:

* Kiểm chứng thành công cả 6 kịch bản demo end-to-end của hệ thống *S3 Data Lifecycle Advisor with Amazon Bedrock* với cam kết an toàn tuyệt đối trên source bucket và giám sát đầy đủ trên CloudWatch.
* Hoàn thiện và xuất bản trang báo cáo thực tập song ngữ (Anh – Việt) hoàn chỉnh trên GitHub Pages với quy trình build/deploy tự động qua GitHub Actions.
