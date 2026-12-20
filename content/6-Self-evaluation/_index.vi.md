---
title: "Tự đánh giá"
date: 2026-12-20
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong kỳ thực tập tại **Công ty TNHH Amazon Web Services Viet Nam** thuộc chương trình **First Cloud AI Journey** từ ngày **01/10/2026** đến **01/01/2027**, mình có cơ hội bước ra khỏi phạm vi lý thuyết trên giảng đường để trực tiếp thực hành các dịch vụ AWS và tư duy thiết kế kiến trúc đám mây thực tế.  
Xuyên suốt 12 tuần, việc hoàn thành các bài lab hàng tuần, tham gia sự kiện cộng đồng và đảm nhận vai trò **Data & Analytics Engineer (TV2)** trong nhóm `5ChangLinhNguLam` (*S3 Data Lifecycle Advisor with Amazon Bedrock*) đã giúp mình củng cố vững chắc kiến thức về mạng, bảo mật, phân tích dữ liệu serverless, xử lý sự cố và viết tài liệu kỹ thuật.

Dưới đây là bảng tự đánh giá khách quan theo từng tiêu chí kèm nhận xét cụ thể:

| STT | Tiêu chí | Đánh giá | Nhận xét cụ thể |
| --- | --- | :---: | --- |
| 1 | **Kiến thức và kỹ năng chuyên môn** | **Khá** | Nắm vững và thực hành tốt VPC, EC2, S3 (CRR), IAM, Lightsail, Aurora Serverless v2, Glue và Athena; cần tiếp tục đào sâu thêm IaC và quản trị multi-account. |
| 2 | **Khả năng tự học & nghiên cứu** | **Tốt** | Tiếp thu nhanh các dịch vụ mới (AWS CDK, Glue Data Catalog, tối ưu Athena với Parquet, Step Functions) thông qua tài liệu AWS Docs và bài lab Cloud Journey. |
| 3 | **Tính chủ động trong công việc** | **Khá** | Chủ động tạo bộ fixtures và kiểm thử sớm các câu truy vấn Athena; cần mạnh dạn hơn khi đặt câu hỏi phản biện kiến trúc trong các buổi trao đổi. |
| 4 | **Tinh thần trách nhiệm** | **Tốt** | Duy trì worklog đầy đủ và hoàn thành đúng hạn toàn bộ hạng mục TV2 (`AnalyticsStack`, 5 câu SQL, 4 Lambda đầu vào, Workshop Phần 1). |
| 5 | **Kỷ luật & tuân thủ quy định** | **Tốt** | Tuân thủ nghiêm túc lộ trình FCAJ, cấu hình Root MFA, AWS Budgets và nguyên tắc IAM Least Privilege trong suốt kỳ thực tập. |
| 6 | **Tính cầu tiến** | **Tốt** | Luôn tiếp thu góp ý từ mentor và thành viên nhóm để chuẩn hóa JSON schema, lọc dữ liệu SQL và hoàn thiện tài liệu song ngữ. |
| 7 | **Kỹ năng giao tiếp** | **Khá** | Trình bày tài liệu hướng dẫn và báo cáo Markdown mạch lạc; cần tiếp tục rèn luyện thêm sự tự tin khi thuyết trình kỹ thuật bằng tiếng Anh. |
| 8 | **Làm việc nhóm (Teamwork)** | **Tốt** | Phối hợp nhịp nhàng với nhóm `5ChangLinhNguLam` qua Git, thống nhất chặt chẽ hợp đồng dữ liệu giữa TV2 (Analytics) với TV3/TV4 (Rule Engine & Bedrock/Step Functions). |
| 9 | **Ứng xử chuyên nghiệp** | **Tốt** | Giữ thái độ tôn trọng, cầu thị và tinh thần hỗ trợ lẫn nhau với mentor, đồng đội và cộng đồng tại các sự kiện offline. |
| 10 | **Năng lực giải quyết vấn đề** | **Khá** | Tự xử lý hiệu quả các lỗi khớp schema Glue/Athena, tách prefix S3 và unit test Lambda; đang rèn tốc độ phân tích nguyên nhân gốc qua CloudWatch Logs. |
| 11 | **Đóng góp cho Workshop / Nhóm** | **Tốt** | Phụ trách trọn vẹn tầng Data & Analytics (`fixtures/`, `AnalyticsStack`, 5 câu SQL Athena, 4 Lambda đầu vào, `test_tv2_data_analytics.py`) và biên soạn Workshop Phần 1 song ngữ. |
| 12 | **Tổng thể** | **Khá** | Tiến bộ rõ rệt từ nền tảng AWS cơ bản đến triển khai hoàn chỉnh một phân hệ serverless analytics trong dự án nhóm, xác định rõ các điểm cần phát triển tiếp. |

### Điểm cần cải thiện

* Chuyển dần từ thao tác thủ công trên AWS Console sang triển khai bằng Infrastructure as Code (AWS CDK / CloudFormation / Terraform) để hệ thống dễ tái lập và kiểm soát hơn.
* Rèn kỹ năng phân tích nguyên nhân gốc rễ (root-cause analysis) thông qua đọc tài liệu chính thức của AWS và kiểm tra CloudWatch Logs/CloudTrail một cách có hệ thống.
* Nâng cao kỹ năng thuyết trình kỹ thuật bằng tiếng Anh, đặc biệt khi giải thích các đánh đổi kiến trúc (chi phí, bảo mật, độ sẵn sàng cao) trong các buổi review.
