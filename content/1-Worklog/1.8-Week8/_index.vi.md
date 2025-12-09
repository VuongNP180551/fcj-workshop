---
title: "Worklog Tuần 8"
date: 2025-10-27
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Nội dung bên dưới chỉ mang tính tham khảo và **không nên sao chép nguyên văn** vào báo cáo thực tập chính thức.
{{% /notice %}}

### Mục tiêu tuần 8:

* Nắm bắt đầy đủ các yêu cầu về kiến trúc hệ thống mà dự án cần.
* Tăng khả năng sử dụng draw.io để dựng các sơ đồ kỹ thuật chuyên nghiệp.
* Hiểu được cách các dịch vụ AWS phối hợp với nhau, bao gồm: mạng, máy chủ, cơ sở dữ liệu, quy trình CI/CD và giám sát hệ thống.
* Hoàn thiện **Network Architecture Diagram** và gửi mentor xem xét.

### Công việc được thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tham khảo |
| --- | -------- | ------------ | ---------------- | ---------------- |
| 2 | - Làm rõ yêu cầu kiến trúc từ mentor <br> - Xác định phạm vi sơ đồ (VPC, subnet, routing, frontend, backend, database, CI/CD…) | 2025-10-27 | 2025-10-27 | FCJ Internal |
| 3 | - Khởi tạo bản phác thảo sơ đồ trên draw.io <br> - Thêm VPC, các subnet và Internet Gateway <br> - Bổ sung Route 53, CloudFront và S3 cho frontend | 2025-10-28 | 2025-10-28 | AWS Docs |
| 4 | - Tích hợp API Gateway, EC2 và Security Groups <br> - Thiết lập RDS trong private subnet <br> - Mô tả luồng xử lý: FE → CloudFront → API → EC2 → RDS | 2025-10-29 | 2025-10-29 | AWS Architecture Icons |
| 5 | - Hoàn chỉnh phần CI/CD (CodePipeline, CodeBuild, CloudFormation) <br> - Thêm Cognito/Auth và củng cố lớp bảo mật | 2025-10-30 | 2025-10-30 | aws.amazon.com |
| 6 | - Điều chỉnh bố cục sơ đồ, màu sắc và khoảng cách <br> - Gắn số thứ tự cho các luồng xử lý <br> - Xuất file sơ đồ và gửi phản hồi cho mentor | 2025-10-31 | 2025-10-31 | FCJ Internal |
| 7 | - Nhận nhận xét từ mentor: cập nhật cấu trúc subnet, luồng API và phần bảo mật <br> - Chỉnh sửa theo góp ý | 2025-11-01 | 2025-11-01 | Thảo luận trực tiếp |
| CN | - Tóm tắt các kinh nghiệm rút ra khi xây dựng kiến trúc <br> - Hoàn tất Worklog tuần 9 | 2025-11-02 | 2025-11-02 | |

### Kết quả đạt được trong tuần 8:

* Hoàn thành sơ đồ **AWS Network Architecture** với toàn bộ thành phần chính:
  * Route 53, CloudFront và S3 phục vụ frontend.
  * API Gateway kết nối EC2 backend.
  * Thiết lập NAT Gateway và Internet Gateway.
  * RDS được triển khai trong private subnet.
  * Hệ thống CI/CD gồm CodePipeline, CodeBuild, CloudFormation.
  * Công cụ giám sát và bảo mật: CloudWatch, CloudTrail, IAM, Secrets Manager, SNS.

* Củng cố hiểu biết về mối liên kết giữa các thành phần AWS:
  * Cách request đi từ frontend tới backend.
  * Ý nghĩa việc tách subnet public và private.
  * Cơ chế NAT hỗ trợ EC2 truy cập internet có kiểm soát.
  * Chuỗi luồng dữ liệu API Gateway → EC2 → RDS.

* Nâng cao kỹ năng xây dựng sơ đồ chuẩn AWS:
  * Sử dụng icon đúng chuẩn AWS và nhóm các dịch vụ theo tầng.
  * Thiết kế cấu trúc nhiều lớp và đánh số luồng rõ ràng.

* Đã chỉnh sửa, hoàn thiện và gửi sơ đồ cho mentor phản hồi.
