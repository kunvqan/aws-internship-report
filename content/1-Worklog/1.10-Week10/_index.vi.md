---
title: "Worklog Tuần 10"
date: 2026-12-05
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Khởi động và chốt bản Proposal của nhóm `5ChangLinhNguLam`: **S3 Data Lifecycle Advisor with Amazon Bedrock** (`us-east-1`), thống nhất 4 JSON Schema và đặc tả cho Rule Engine.
* Tham gia sự kiện offline **AWS re:Invent Watch and Build Party** và thực hành phát triển ứng dụng cloud với AI (Kiro / AI-DLC).

### Các công việc triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Phối hợp nhóm `5ChangLinhNguLam` hoàn thiện **Proposal** (*S3 Data Lifecycle Advisor with Amazon Bedrock*) với 4 ranh giới bảo mật (Source Read-Only, Analytics, Orchestration & AI, Human Approval) | 30/11/2026 | 30/11/2026 | [Proposal](../../2-proposal/) |
| 2 | - Chốt 4 JSON Schema (`scan-input.json`, `evidence-bundle.json`, `advisor-output.json`, `recommendation.json`) và thiết kế đặc tả **Deterministic Rule Engine** (ngưỡng `>= 128 KiB`, thời gian lưu tối thiểu 30/90/180 ngày, Object Lock/Legal Hold) | 01/12/2026 | 01/12/2026 | [Proposal](../../2-proposal/) |
| 3 | - Rà soát bảng dự toán chi phí trên AWS Pricing Calculator (`$0.56/tháng` cho ~100 lượt quét) và lên kế hoạch phần Backend/Rule Engine (`normalize_evidence`, `evaluate_rules`, `lifecycle_merge`) | 02/12/2026 | 02/12/2026 | [Proposal](../../2-proposal/) |
| 4 | - Nghiên cứu Amazon Bedrock Converse API, cơ chế chống Prompt Injection và chuẩn bị môi trường AWS Free Tier cho buổi mini-hackathon cuối tuần | 03/12/2026 | 04/12/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - **Sự kiện:** Tham dự **AWS re:Invent Watch and Build Party** tại tầng 26 Bitexco (TP.HCM); tìm hiểu Kiro, Kiro CLI, Harness/MCP và tham gia mini-hackathon theo nhóm với giới hạn 50 credit | 05/12/2026 | 05/12/2026 | [Event 1](../../4-eventparticipated/4.1-event1/) |

### Kết quả đạt được tuần 10:

* Hoàn thiện bản Proposal dự án *S3 Data Lifecycle Advisor with Amazon Bedrock* của nhóm và chốt kiến trúc cùng hợp đồng JSON cho phần Backend / Rule Engine.
* Tích lũy trải nghiệm thực chiến tại **AWS re:Invent Watch and Build Party**, nắm bắt tư duy AI-DLC và cách quản lý ngân sách tài nguyên hiệu quả khi xây dựng sản phẩm trên AWS.
