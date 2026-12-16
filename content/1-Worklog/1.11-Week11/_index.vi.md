---
title: "Worklog Tuần 11"
date: 2026-12-11
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Xây dựng và triển khai tầng **Data & Analytics (`AnalyticsStack`)** cho dự án cuối kỳ của nhóm **S3 Data Lifecycle Advisor with Amazon Bedrock** (`us-east-1`): AWS Glue Data Catalog, Amazon Athena Workgroup, 5 câu truy vấn SQL và 4 hàm Lambda đầu vào.
* Kiểm thử các thành phần phân tích dữ liệu bằng unit test (`pytest`) và biên soạn tài liệu song ngữ **Workshop Phần 1 – S3 Inventory, Glue & Athena**.

### Các công việc triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Tải các object demo và bộ fixtures Parquet/CSV (`reports/old/`, `small/`, `archive/`, `logs/old/`) lên `SourceBucket` và `InventoryBucket` theo các prefix tách biệt | 07/12/2026 | 07/12/2026 | [Workshop Phần 1](../../5-workshop/5.3-part1-data-analytics/) |
| 2 | - Phát triển và deploy CDK **`AnalyticsStack`**: AWS Glue database `s3_lifecycle_advisor` gồm 3 external table (`object_inventory_csv`, `object_inventory_parquet`, `storage_class_analysis_csv`) và Amazon Athena Workgroup `s3-lifecycle-advisor-workgroup` (`SSE_S3`) | 08/12/2026 | 08/12/2026 | [Workshop Phần 1](../../5-workshop/5.3-part1-data-analytics/) |
| 3 | - Viết và chạy kiểm thử 5 câu truy vấn SQL trên Amazon Athena Console (`create_inventory_table.sql`, `storage_by_class.sql`, `old_objects.sql`, `noncurrent_versions.sql`, `access_summary.sql`) để phân tích tuổi, kích thước, phiên bản cũ và bằng chứng truy cập | 09/12/2026 | 09/12/2026 | [Workshop Phần 1](../../5-workshop/5.3-part1-data-analytics/) |
| 4 | - Xây dựng và kiểm thử **4 hàm Lambda đầu vào** (`validate-input`, `check-freshness`, `read-lifecycle-config`, `run-athena-queries`) qua AWS CLI và `pytest` (`tests/unit/test_tv2_data_analytics.py`) | 10/12/2026 | 10/12/2026 | [Workshop Phần 1](../../5-workshop/5.3-part1-data-analytics/) |
| 5 | - Biên soạn tài liệu song ngữ **Workshop Phần 1 – S3 Inventory, Glue & Athena** (`EN/VI`) kèm ảnh chụp AWS Console (`part1-*.png`) và đóng góp nội dung **Blog #1** | 11/12/2026 | 11/12/2026 | [Workshop Phần 1](../../5-workshop/5.3-part1-data-analytics/) |

### Kết quả đạt được tuần 11:

* Hoàn thiện trọn vẹn tầng Data & Analytics (`AnalyticsStack`, Glue Data Catalog, Athena Workgroup, 5 câu SQL, 4 Lambda đầu vào và bộ unit test) cho nhóm `5ChangLinhNguLam`.
* Hoàn tất Workshop Phần 1 song ngữ kèm đầy đủ ảnh minh chứng Glue Data Catalog và kết quả truy vấn Athena.

![Các bảng AWS Glue Data Catalog trong s3_lifecycle_advisor](/images/5-Workshop/5.3-Part1-Data-Analytics/part1-glue-catalog-tables.png)

![Kết quả truy vấn Amazon Athena trên dữ liệu Inventory Parquet](/images/5-Workshop/5.3-Part1-Data-Analytics/part1-athena-query-results.png)
