---
title: "Worklog Tuần 10"
date: 2026-12-05
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Khởi động và chốt bản Proposal của nhóm `5ChangLinhNguLam`: **S3 Data Lifecycle Advisor with Amazon Bedrock** (`us-east-1`), đảm nhận vai trò **TV2 – Data & Analytics Engineer** (`fixtures/`, AWS Glue Data Catalog, Athena Workgroup, SQL queries và 4 Lambda đầu vào).
* Tham gia sự kiện offline **AWS re:Invent Watch and Build Party** và thực hành phát triển ứng dụng cloud với AI (Kiro / AI-DLC).

### Các công việc triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Phối hợp nhóm `5ChangLinhNguLam` hoàn thiện **Proposal** (*S3 Data Lifecycle Advisor with Amazon Bedrock*) với 4 ranh giới bảo mật (Source Read-Only, Analytics, Orchestration & AI, Human Approval) | 30/11/2026 | 30/11/2026 | [Proposal](../../2-proposal/) |
| 2 | - Thiết kế luồng **Data & Analytics (TV2)**: tách bạch metadata từ S3 Inventory (`LastModifiedDate`) với dữ liệu tần suất truy cập từ S3 Storage Class Analysis (`retrieval_requests`, `retrieved_bytes`) | 01/12/2026 | 01/12/2026 | [Workshop Phần 1](../../5-workshop/5.3-part1-data-analytics/) |
| 3 | - Xây dựng bộ dữ liệu mẫu **`fixtures/`** (`inventory.csv`, `inventory.parquet`, `storage-class-analysis.csv`, `lifecycle-existing.json`, `lifecycle-conflict.json`) qua `scripts/generate_fixtures.py` và `scripts/upload_demo_data.py` | 02/12/2026 | 03/12/2026 | [Workshop Phần 1](../../5-workshop/5.3-part1-data-analytics/) |
| 4 | - Rà soát bảng dự toán chi phí trên AWS Pricing Calculator (`$0.56/tháng` cho ~100 lượt quét, tối ưu Athena với Parquet) và chuẩn bị môi trường cho buổi mini-hackathon cuối tuần | 04/12/2026 | 04/12/2026 | [Proposal](../../2-proposal/) |
| 5 | - **Sự kiện:** Tham dự **AWS re:Invent Watch and Build Party** tại tầng 26 Bitexco (TP.HCM); tìm hiểu Kiro, Kiro CLI, Harness/MCP và tham gia mini-hackathon theo nhóm với giới hạn 50 credit | 05/12/2026 | 05/12/2026 | [Event 1](../../4-eventparticipated/4.1-event1/) |

### Kết quả đạt được tuần 10:

* Hoàn thiện bản Proposal dự án *S3 Data Lifecycle Advisor with Amazon Bedrock* của nhóm và xây dựng xong bộ `fixtures/` cùng script tải dữ liệu lên S3 cho toàn bộ kịch bản demo.
* Tích lũy trải nghiệm thực chiến tại **AWS re:Invent Watch and Build Party**, nắm bắt tư duy AI-DLC và cách quản lý ngân sách tài nguyên hiệu quả khi xây dựng sản phẩm trên AWS.
