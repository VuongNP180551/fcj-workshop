---
title: "Cloud Mastery Series #2: DevOps trên AWS – Báo cáo tổng kết"
date: 2025-11-17
weight: 2
chapter: false
pre: "<b> 2. </b>"
---


## Tổng quan sự kiện
- **Sự kiện:** Cloud Mastery Series #2: DevOps on AWS
- **Địa điểm :** AWS Vietnam Office, Bitexco Financial Tower, District 1, Ho Chi Minh City


## Mục tiêu sự kiện
- Giới thiệu văn hóa và nguyên tắc DevOps trên AWS, bao gồm các chỉ số quan trọng như tần suất triển khai (deployment frequency) và thời gian phục hồi trung bình (MTTR).
- Khám phá các dịch vụ AWS để xây dựng pipeline CI/CD, từ quản lý mã nguồn đến triển khai tự động.
- Tìm hiểu về Infrastructure as Code (IaC) với các công cụ như CloudFormation và CDK để quản lý hạ tầng một cách nhất quán.
- Nắm vững kiến thức cơ bản về container và các dịch vụ container trên AWS để triển khai ứng dụng có khả năng mở rộng.
- Thảo luận về giám sát, quan sát hệ thống và thực hành DevOps, cùng các ví dụ thực tế và định hướng phát triển nghề nghiệp.

## Diễn giả
- **Bao Huynh** – AWS Community Builder
- **Thinh Nguyen** – AWS Community Builder
- **Vi Tran** – AWS Community Builder

## Điểm nổi bật
### Thách thức khi quản lý hạ tầng thủ công (“ClickOps”)
- Quá trình triển khai tốn thời gian, gây trì hoãn.
- Dễ phát sinh lỗi thủ công và cấu hình không đồng nhất giữa các môi trường.
- Khó khăn trong hợp tác nhóm và duy trì cấu hình có thể tái tạo.

### Giới thiệu Infrastructure as Code (IaC)
- Quản lý tài nguyên đám mây thông qua mã thay vì thao tác thủ công trên giao diện.
- Lợi ích: tự động hóa, khả năng mở rộng, tái tạo và giảm thiểu lỗi trong provisioning.

### AWS CloudFormation
- Dịch vụ IaC gốc của AWS, dùng YAML hoặc JSON để định nghĩa và triển khai stack tài nguyên.
- Tự động tạo, cập nhật và xóa các tài nguyên theo nhóm.
- Hỗ trợ phát hiện drift để nhận biết và xử lý các sai lệch so với template.

### AWS Cloud Development Kit (CDK)
- Framework cho phép định nghĩa IaC bằng các ngôn ngữ lập trình quen thuộc như Python, TypeScript, Java.
- Các construct ở nhiều cấp độ: L1 (mapping trực tiếp CloudFormation), L2 (mặc định thân thiện với dev), L3 (pattern có sẵn).
- CLI hỗ trợ khởi tạo dự án, tổng hợp template, triển khai stack và kiểm tra drift.

### Lựa chọn công cụ IaC
- Xem xét môi trường đơn hay đa đám mây, trình độ nhóm (dev hay ops), và tính tương thích của hệ sinh thái.
- So sánh với Terraform (sử dụng HCL, hỗ trợ đa nhà cung cấp).

### Docker và container
- Container là đơn vị nhẹ, dễ di chuyển, chứa ứng dụng và các phụ thuộc.
- Dockerfile để xây dựng image, đảm bảo tính nhất quán giữa dev, test và production.
- Amazon ECR để lưu trữ, quét và quản lý image an toàn.

### Dịch vụ điều phối container AWS
- **Amazon ECS**: quản lý container Docker, hỗ trợ EC2 hoặc Fargate.
- **Amazon EKS**: chạy Kubernetes cluster với auto-scaling và cập nhật tự động.
- **AWS App Runner**: triển khai web app serverless từ code hoặc image.
- So sánh: ECS đơn giản, tích hợp AWS; EKS linh hoạt, theo chuẩn Kubernetes.

### CI/CD trên AWS
- Quản lý mã nguồn với **CodeCommit**, sử dụng GitFlow hoặc trunk-based development.
- Build & test với **CodeBuild**, triển khai với **CodeDeploy** (blue/green, canary, rolling).
- Orchestration bằng **CodePipeline** để tự động hóa toàn bộ quá trình.
- Demo pipeline hoàn chỉnh từ commit đến triển khai production.

### Giám sát và quan sát hệ thống
- **AWS CloudWatch**: thu thập metrics, logs, tạo dashboard & alert.
- **AWS X-Ray**: theo dõi request, phát hiện bottleneck hiệu suất.
- Thực hành tốt: alert, on-call, visibility toàn stack.

### Thực hành DevOps & case study
- Chiến lược nâng cao: feature flags, A/B testing, tích hợp automated testing.
- Quản lý sự cố: postmortem không đổ lỗi, học hỏi từ startup & enterprise.

## Những điểm rút ra
### Tư duy DevOps
- Hợp tác dev & ops để tăng tốc triển khai.
- Tập trung vào các chỉ số DORA để đo lường tốc độ & độ tin cậy.
- Văn hóa cải tiến liên tục dựa trên nhu cầu kinh doanh.

### Thực hành kỹ thuật
- Sử dụng IaC để quản lý hạ tầng tự động, version-controlled.
- Dùng CDK construct để tái sử dụng pattern, phù hợp setup phức tạp.
- Triển khai container với ECS/EKS dựa trên workload & kỹ năng nhóm.
- Xây dựng CI/CD pipeline mạnh để release thường xuyên, rủi ro thấp.

### Quan sát & độ tin cậy
- Tích hợp CloudWatch & X-Ray để giám sát chủ động, xử lý sự cố nhanh.
- Dùng chiến lược triển khai canary để giảm downtime.
- Kiểm tra drift định kỳ, áp dụng lifecycle policy cho container.

### Tiếp cận hiện đại
- Đánh giá setup hiện tại trước khi chuyển sang microservices hoặc container.
- Triển khai theo giai đoạn, thử nghiệm App Runner cho kết quả nhanh.
- Đo lường hiệu quả qua tiết kiệm chi phí, tốc độ lặp nhanh, cải thiện agility.

### Ứng dụng vào công việc
- Tích hợp Git & CodePipeline vào workflow hiện tại để tự động hóa.
- Thử nghiệm CDK trong pilot project để nâng cao năng suất dev.
- Thiết lập dashboard quan sát để cải thiện thời gian phản ứng sự cố.
- Tổ chức event storming để mô hình kiến trúc container.
- Theo đuổi chứng chỉ AWS DevOps để phát triển sự nghiệp.

## Trải nghiệm sự kiện
- **Học hỏi từ chuyên gia:** Các AWS Community Builder chia sẻ kiến thức thực tiễn, demo sinh động và ví dụ deployment microservices.
- **Học kỹ thuật thực hành:** Thực hành pipeline CI/CD, IaC và container, đánh giá trade-off giữa ECS & EKS, phát hiện drift, thiết lập monitoring.
- **Sử dụng công cụ AWS hiệu quả:** CDK đơn giản hóa IaC với code, App Runner hỗ trợ triển khai nhanh, tích hợp công cụ quan sát tối ưu hiệu suất ứng dụng.
- **Kết nối & tương tác:** Q&A, thảo luận nhóm giúp trao đổi ý tưởng về lựa chọn công cụ, phát triển nghề nghiệp, gắn công nghệ với mục tiêu kinh doanh.

### Bài học rút ra
- Từ thủ công sang tự động hóa IaC & CI/CD giúp giảm rủi ro, tăng hiệu quả.
- Cân bằng orchestrator container để mở rộng mà không quá phức tạp.
- Áp dụng observability & postmortem thúc đẩy văn hóa DevOps bền vững.
