---
title: "Event 3"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài Thu Hoạch Sự Kiện: "FCAJ x FPTU: Cloud Mastery"

### 1. Thông tin chung

* **Tên sự kiện:** FCAJ x FPTU: Cloud Mastery (Workshop *Cloud Enterprise in Action / Cloud Mastery*)
* **Đơn vị phối hợp tổ chức:** Chương trình First Cloud AI Journey (FCJ / FCAJ) và Trường Đại học FPT (FPTU)
* **Hình thức:** Offline (tổ chức trực tiếp tại hội trường với các hoạt động tương tác, quét mã QR làm quiz và trao quà trực tiếp)
* **Ngày & Thời gian:** 12/12/2026 | 09:00 – 12:00
* **Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh
* **Vai trò trong sự kiện:** Người tham dự

---

### 2. Mục đích của sự kiện

* Bổ sung kiến thức và kỹ năng thực tế về vận hành hệ thống đám mây (**CloudOps**) và kiến trúc doanh nghiệp trên AWS (ở cấp độ 300+ đến 400) cho sinh viên Đại học FPT đang tham gia thực tập (OJT) hoặc học tập về AWS.
* Giúp sinh viên nhận diện khoảng cách giữa việc làm đồ án/lab nhỏ trên trường và môi trường doanh nghiệp thực tế (bài toán nhiều nhóm phát triển, tuân thủ quy định ngân hàng, tự động hóa và thiết kế hệ thống chịu lỗi).
* Trang bị tư duy (mindset) và các từ khóa nền tảng về triển khai an toàn, tự động hóa vận hành, kết nối mạng đa tài khoản (multi-account) và tính sẵn sàng cao (High Availability) để sinh viên tự đào sâu khi đi làm.
* Tạo không khí giao lưu, củng cố kiến thức thông qua các câu hỏi trắc nghiệm nhanh và trò chơi đánh boss tương tác cuối buổi.

---

### 3. Danh sách diễn giả

* **Duy Khánh** – FCJ Admin (thành viên team FCJ)
* **Phúc Khang** – Thành viên của FCJ (FCAJ)
* **Lê Tấn Lực** – Cloud Native Engineer tại LBC Corporation
* **Nguyễn Văn Duy Khiêm** – DevOps Engineer tại Style Solution
* **Đỗ Hoàng Hiếu** – CloudOps Engineer *(tên doanh nghiệp chưa đề cập trong video)*

---

### 4. Nội dung nổi bật

#### Phiên 1: From Secure Code to Safe Release (Diễn giả: Duy Khánh)
* **Tổng quan về CloudOps:** Giải quyết bài toán vận hành hạ tầng cho nhiều nhóm phát triển song song, bao gồm quản lý chi phí, cung cấp hạ tầng bằng Infrastructure as Code (IaC), phân quyền (AWS IAM), quản trị hệ thống (Service Control Policy, AWS Config), giám sát và xử lý sự cố.
* **Bảo mật mã nguồn với Snyk & Shift Left Security:** Đẩy hoạt động kiểm thử bảo mật về giai đoạn đầu của quy trình phát triển phần mềm để giảm chi phí khắc phục. Công cụ **Snyk** được giới thiệu để quét lỗ hổng mã nguồn tĩnh (SQL injection, prompt injection), phát hiện lỗ hổng CVE trong thư viện phụ thuộc và gợi ý bản vá, cũng như quét container base image và IaC.
* **Chiến lược Deploy an toàn:** Phân tích rủi ro của kiểu triển khai *Big Bang* (ghi đè trực tiếp lên bản cũ) và so sánh 3 chiến lược thay thế: **Rolling** (thay tuần tự từng phần, rollback chậm), **Blue-Green** (nhân đôi hạ tầng và chuyển traffic, rollback nhanh) và **Canary** (triển khai cho một tỷ lệ nhỏ người dùng trước khi mở rộng dần).
* **Release an toàn với LaunchDarkly:** Phân biệt rõ **Deploy** (đưa code lên môi trường) và **Release** (người dùng nhìn thấy tính năng); sử dụng **Feature Flag** qua LaunchDarkly để bật/tắt tính năng theo nhóm người dùng và rollback tức thì khi phát sinh lỗi.

#### Phiên 2: Tự động hóa CloudOps – Build, Break, Heal (Diễn giả: Phúc Khang)
* **Chuyển dịch mô hình vận hành:** Từ ví dụ 50 lập trình viên khiến đội CloudOps mất 150/200 giờ công mỗi tuần chỉ để tạo môi trường, phiên chia sẻ đặt mục tiêu chuyển từ vận hành thủ công sang **Self-service**, **Self-healing** và **Autonomous**.
* **Build (Standardize – Hạ tầng là sản phẩm):** Xây dựng Internal Developer Platform bằng **Backstage** để lập trình viên tự tạo môi trường theo "Golden Path" (tích hợp sẵn code mẫu, Dockerfile, Terraform, GitHub Actions xác thực qua OIDC không lưu khóa dài hạn, đẩy image lên **Amazon ECR** và chạy trên **Amazon ECS Fargate**, kèm giới hạn AWS IAM và tag bắt buộc). Kết hợp **Ephemeral Environments** tự tạo môi trường tạm theo từng Pull Request và tự xóa khi đóng PR hoặc hết thời gian sống (TTL).
* **Break (Prove – Chủ động thử lỗi với Chaos Engineering):** Áp dụng quy trình 4 bước (*Steady State, Hypothesis, Inject Fault, Observe*) bằng **AWS Fault Injection Service (FIS)** kết hợp cảm biến dừng khẩn cấp **Amazon CloudWatch** để kiểm thử khả năng chịu lỗi (như dừng 1 task trên Amazon ECS) trong phạm vi blast radius kiểm soát được.
* **Heal (Automate – Vòng lặp tự chữa lành):** Xây dựng vòng lặp *Detect – Decide – Act – Verify*: phát hiện bất thường qua **Amazon CloudWatch Alarm**, chuyển sự kiện qua **Amazon EventBridge** tới **AWS Step Functions** để quyết định, thực thi rollback trên ECS bằng **AWS Lambda** hoặc **AWS Systems Manager (SSM) Automation**, sau đó xác minh lại.
* **Agentic Ops:** Giới thiệu 3 cấp độ tự động hóa gồm *Automation* (chạy theo luật định sẵn), *AIOps* (đọc metric/log và gợi ý) và *Agentic Ops* (AI Agent tự điều tra theo vòng lặp, tra cứu runbook bằng RAG và đề xuất xử lý dưới quyền tối thiểu có con người phê duyệt).

#### Phiên 3: Kết nối mạng Multi-Account trên AWS trong bài toán Ngân hàng (Diễn giả: Lê Tấn Lực & Nguyễn Văn Duy Khiêm)
* **Tách Account & Kiến thức nền tảng VPC:** Các ngân hàng tách riêng AWS Account theo nghiệp vụ (Mobile App, Payment, Fraud, Lending, Data) để đáp ứng tuân thủ (compliance) và cô lập rủi ro. Ôn lại các thành phần cốt lõi gồm CIDR block (AWS giữ lại 5 IP trong mỗi subnet), Route Table, Security Group và Network ACL.
* **VPC Peering & Phần cứng AWS Nitro:** Cho phép giao tiếp trực tiếp giữa các VPC không qua Internet, sử dụng Nitro Card for VPC để mã hóa gói tin ở tầng phần cứng. Nhược điểm là không có tính chất bắc cầu (no transitive routing), không được trùng dải IP và rất khó quản lý khi số lượng VPC tăng cao (10 VPC cần 45 kết nối peering, 20 VPC cần 190 kết nối).
* **AWS Transit Gateway & Kiến trúc Hub-and-Spoke:** Đóng vai trò trạm trung chuyển tập trung (hỗ trợ tới 5.000 attachment) được chia sẻ cho toàn Organization qua **AWS Resource Access Management (AWS RAM)**. Hỗ trợ cô lập môi trường Dev/Prod bằng Route Table (association & propagation), gom NAT Gateway và Firewall vào một **Egress VPC** chung, đồng thời kết nối với hạ tầng on-premises (Core Banking) qua **AWS Site-to-Site VPN** hoặc **AWS Direct Connect**.
* **Inspection VPC & Gateway Load Balancer:** Triển khai Security Account riêng chứa Inspection VPC với các Firewall VM đứng sau **Gateway Load Balancer** để cân bằng tải và mở rộng ngang; bật **Appliance Mode** trên Transit Gateway để tránh rớt gói tin khi đi qua các AZ khác nhau.
* **Lựa chọn giải pháp theo quy mô:** Với 2–3 VPC nên dùng VPC Peering để tiết kiệm chi phí; từ 3 VPC trở lên hoặc cần phân tách môi trường và kết nối on-premises, doanh nghiệp chọn **AWS Transit Gateway** để tối ưu công sức vận hành.

#### Phiên 4: High Availability (HA) trong doanh nghiệp (Diễn giả: Đỗ Hoàng Hiếu)
* **Kiến trúc Multi-AZ thực tế:** Qua trò chơi tương tác *"Sống hay Sập"* với 4 kịch bản, diễn giả chỉ ra hệ thống dù vẽ Multi-AZ vẫn có thể sập nếu tồn tại điểm lỗi đơn lẻ (ví dụ NAT Gateway chỉ đặt ở AZ gặp sự cố) hoặc cấu hình Health Check sai.
* **Phân loại sự cố & Chỉ số HA:** Phân biệt các mức sự cố từ tắt instance, mất cả AZ đến lỗi xám (**gray failure** – hệ thống đã hỏng nhưng Health Check vẫn báo xanh). Trình bày các chỉ số bắt buộc khi thiết kế HA gồm **RTO** (Recovery Time Objective), **RPO** (Recovery Point Objective), **SLO** (Service Level Objective) và công thức tính Availability.
* **Static Stability & Control Plane vs. Data Plane:** Áp dụng nguyên tắc dự phòng sẵn $N/(N-1)$ để hệ thống tự gánh tải ngay khi mất một AZ mà không phải phụ thuộc vào Control Plane (tạo thêm tài nguyên mới lúc sự cố), ưu tiên cơ chế khôi phục dựa trên Data Plane.
* **Tinh chỉnh Health Check & Kiểm thử:** Lưu ý các thông số mặc định của **Application Load Balancer (ALB)** và **Auto Scaling Group** (interval 30 giây, grace period 300 giây, deregistration delay, tránh để matcher nhận cả mã lỗi `401/403/404`). Giới thiệu các công cụ kiểm chứng như **ARC Zonal Shift**, **AWS FIS** và **AWS Resilience Hub**.

#### Hoạt động tổng kết: Minigame Quiz "Đánh Boss"
* Sinh viên quét mã QR tham gia nền tảng quiz nội bộ do nhóm phát triển, đồng lòng trả lời câu hỏi ôn tập để đánh boss và trao quà (nón cùng bộ sticker AWS) cho top 5 người chơi đạt điểm cao nhất.

---

### 5. Bài học rút ra & Ứng dụng thực tế

1. **Áp dụng "Shift Left Security" và tách biệt Deploy với Release:** Tích hợp công cụ quét lỗ hổng (như Snyk) ngay từ bước viết code/CI và ưu tiên các chiến lược triển khai an toàn (Blue-Green, Canary hoặc Feature Flag với LaunchDarkly) thay cho Big Bang để giảm thiểu rủi ro khi cập nhật hệ thống production.
2. **Chuẩn hóa hạ tầng tự phục vụ và chủ động kiểm thử lỗi:** Khi làm dự án nhóm trên AWS, có thể xây dựng template chuẩn (Terraform, GitHub Actions với OIDC, Amazon ECS Fargate) kết hợp giới hạn quyền AWS IAM chặt chẽ; đồng thời diễn tập sự cố bằng AWS FIS và tự động hóa cảnh báo/rollback qua Amazon CloudWatch, Amazon EventBridge, AWS Step Functions và AWS Lambda.
3. **Thiết kế mạng Multi-Account có khả năng mở rộng:** Không dồn toàn bộ tài nguyên vào một AWS Account duy nhất khi xây dựng hệ thống lớn; khi có từ 3 VPC trở lên hoặc cần kết nối hạ tầng tại chỗ (AWS Site-to-Site VPN / AWS Direct Connect), nên chuyển sang AWS Transit Gateway kết hợp AWS RAM và Inspection VPC để quản trị tập trung và đảm bảo bảo mật.
4. **Thiết kế High Availability thực chất (tránh "Multi-AZ trên giấy"):** Cần xác định rõ chỉ số RTO, RPO, SLO ngay từ đầu; loại bỏ các điểm lỗi đơn lẻ (như NAT Gateway chỉ đặt ở một AZ), tính toán Static Stability ($N/(N-1)$) và cấu hình đúng Health Check trên ALB/Auto Scaling Group để tránh lỗi xám.
5. **Chủ động đào sâu từ các từ khóa thực tế:** Kiến thức doanh nghiệp trong sự kiện ở mức độ chuyên sâu (300–400), vì vậy việc ghi lại các từ khóa và tự thực hành thêm sau workshop sẽ giúp chuyển hóa nhanh kiến thức thành kỹ năng khi bước vào dự án thực tế.

#### Một số hình ảnh khi tham gia sự kiện

<!-- Thêm ảnh check-in của bạn vào static/images/4-EventParticipated/event3-checkin.jpg rồi bỏ comment dòng dưới -->
<!-- ![Ảnh check-in sự kiện FCAJ x FPTU: Cloud Mastery](/images/4-EventParticipated/event3-checkin.jpg) -->
