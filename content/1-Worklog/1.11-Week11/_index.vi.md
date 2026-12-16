---
title: "Worklog Tuần 11"
date: 2026-12-11
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Xây dựng và triển khai tầng **Data & Analytics (`AnalyticsStack`)** cho dự án **S3 Data Lifecycle Advisor**: AWS Glue Data Catalog, Amazon Athena Workgroup, 5 câu truy vấn SQL, 4 hàm Lambda đầu vào, Unit Tests và biên soạn **Workshop Phần 1** song ngữ.
* Triển khai và vận hành máy chủ ứng dụng thực tế (`adspbooking-prod`) trên Amazon EC2 tại `ap-southeast-1` kèm Elastic IP cố định.

### Các công việc triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - **Thực hành:** Khởi tạo máy chủ EC2 **`adspbooking-prod`** (`t3.small`, `ap-southeast-1a`, key pair `adspbooking`) kèm **Elastic IP** cố định và Security Group | 07/12/2026 | 07/12/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Phát triển CDK **`AnalyticsStack`**: Glue database `s3_lifecycle_advisor` gồm 3 external table (`object_inventory_csv`, `object_inventory_parquet`, `storage_class_analysis_csv`) và Athena Workgroup `s3-lifecycle-advisor-workgroup` (`SSE_S3`) | 08/12/2026 | 08/12/2026 | [Workshop Phần 1](../../5-workshop/5.3-part1-data-analytics/) |
| 3 | - Viết và kiểm thử 5 câu truy vấn SQL trên Amazon Athena Console (`create_inventory_table.sql`, `storage_by_class.sql`, `old_objects.sql`, `noncurrent_versions.sql`, `access_summary.sql`) | 09/12/2026 | 09/12/2026 | [Workshop Phần 1](../../5-workshop/5.3-part1-data-analytics/) |
| 4 | - Xây dựng và kiểm thử **4 hàm Lambda đầu vào** (`validate-input`, `check-freshness`, `read-lifecycle-config`, `run-athena-queries`) cùng bộ unit test (`tests/unit/test_tv2_data_analytics.py`) | 10/12/2026 | 10/12/2026 | [Workshop Phần 1](../../5-workshop/5.3-part1-data-analytics/) |
| 5 | - Biên soạn tài liệu song ngữ **Workshop Phần 1 – S3 Inventory, Glue & Athena** (`EN/VI`) kèm ảnh chụp AWS Console (`part1-*.png`) và đóng góp nội dung **Blog #1** | 11/12/2026 | 11/12/2026 | [Workshop Phần 1](../../5-workshop/5.3-part1-data-analytics/) |

### Kết quả đạt được tuần 11:

* Hoàn thiện trọn vẹn tầng Data & Analytics (`AnalyticsStack`, Glue Data Catalog, Athena Workgroup, 5 câu SQL, 4 Lambda đầu vào, unit test và Workshop Phần 1 song ngữ) cho nhóm `5ChangLinhNguLam`.
* Triển khai và vận hành ổn định máy chủ `adspbooking-prod` (`t3.small`, Elastic IP) tại region Singapore (`ap-southeast-1`).

![Các máy chủ EC2 đang hoạt động (adspbooking-prod & discuss-backend) tại ap-southeast-1](/images/aws-evidence/ec2-instances-sg.png)
