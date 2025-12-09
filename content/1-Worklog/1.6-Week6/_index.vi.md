---
title: "Worklog Week 6"
date: 2025-10-13
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---


### Week 6 Objectives:

* Thực hành triển khai VPC, EC2, RDS và thiết lập các cấu hình bảo mật liên quan.
* Triển khai ứng dụng và kiểm thử quy trình sao lưu/khôi phục dữ liệu.
* Làm quen với việc kết nối EC2 thông qua RDP và Fleet Manager.
* Cấu hình cơ sở dữ liệu SQL Server và Oracle trên môi trường nguồn.
* Thực hiện chuyển đổi schema từ MSSQL/Oracle sang Aurora MySQL.
* Thực hành Serverless Migration, xem logs và xử lý các tình huống lỗi.

### Tasks to be performed this week:
| Day | Task | Start Date | End Date | Resources |
| --- | ---- | ---------- | -------- | --------- |
| Mon | - Tạo VPC (Module 06-Lab05-2.1) <br> - Tạo Security Group cho EC2 (Module 06-Lab05-2.2) <br> - Tạo Security Group cho RDS (Module 06-Lab05-2.3) <br> - Tạo DB Subnet Group (Module 06-Lab05-2.4) <br> - Khởi tạo EC2 instance (Module 06-Lab05-3) <br> - Khởi tạo RDS instance (Module 06-Lab05-4) <br> - Triển khai ứng dụng (Module 06-Lab05-5) <br> - Sao lưu và phục hồi dữ liệu (Module 06-Lab05-6) <br> - Dọn dẹp tài nguyên (Module 06-Lab05-7) | 13/10/2025 | 13/10/2025 | <https://000006.awsstudygroup.com/> |
| Tue | - Kết nối EC2 qua RDP Client (Module 06-Lab43-01) <br> - Kết nối EC2 qua Fleet Manager (Module 06-Lab43-02) <br> - Thiết lập SQL Server Source DB (Module 06-Lab43-03) | 14/10/2025 | 14/10/2025 | <https://000043.awsstudygroup.com/> |
| Wed | - Cấu hình và kết nối Oracle Source DB (Module 06-Lab43-04 & 05) <br> - Gỡ Constraint (Module 06-Lab43-06) <br> - Thiết lập mục tiêu MSSQL → Aurora MySQL (Module 06-Lab43-07) <br> - Tạo Migration Project (Module 06-Lab43-08) | 15/10/2025 | 15/10/2025 | <https://000043.awsstudygroup.com/> |
| Thu | - Chuyển đổi schema MSSQL/Oracle → Aurora MySQL (Module 06-Lab43-09 & 10) <br> - Tạo Migration Task & Endpoints (Module 06-Lab43-11) <br> - Kiểm tra dữ liệu trên S3 (Module 06-Lab43-12) | 16/10/2025 | 16/10/2025 | <https://000043.awsstudygroup.com/> |
| Fri | - Tạo Serverless Migration (Module 06-Lab43-13) <br> - Tạo Event Notification (Module 06-Lab43-14) <br> - Kiểm tra nhật ký hệ thống (Module 06-Lab43-15) <br> - Xử lý lỗi Mem Pressure & Table Errors (Module 06-Lab43-16 & 17) | 17/10/2025 | 17/10/2025 | <https://000043.awsstudygroup.com/> |
| Sat | - Tổng hợp kết quả, đánh giá và dọn dẹp toàn bộ tài nguyên | 18/10/2025 | 18/10/2025 | N/A |
| Sun | - Tự đánh giá và chuẩn bị nội dung cho tuần tiếp theo | 19/10/2025 | 19/10/2025 | N/A |

### Week 6 Outcomes:

* **Triển khai mạng & CSDL:**
  * Hoàn tất cấu hình VPC, nhóm bảo mật EC2/RDS và DB Subnet Group.
  * Khởi tạo EC2, RDS, triển khai ứng dụng và kiểm thử sao lưu/khôi phục thành công.

* **Quản lý kết nối EC2:**
  * Kết nối EC2 thành công qua RDP và Fleet Manager.
  * Thiết lập SQL Server và Oracle trên nguồn.

* **Chuyển đổi & di trú dữ liệu:**
  * Thực hiện chuyển đổi schema từ MSSQL/Oracle sang Aurora MySQL.
  * Tạo Migration Task, Endpoints và kiểm tra dữ liệu trên S3.

* **Serverless Migration & vận hành:**
  * Tạo Serverless Migration, thiết lập thông báo và kiểm tra log.
  * Xử lý thành công các tình huống Mem Pressure và lỗi bảng mẫu.

* **Quản lý tài nguyên:**
  * Dọn dẹp toàn bộ các dịch vụ đã triển khai để tránh phát sinh chi phí.

* **Tự đánh giá:**
  * Hiểu rõ quy trình triển khai VPC, EC2, RDS, khả năng restore, kết nối CSDL và chuyển đổi dữ liệu.
  * Nắm chắc thao tác theo dõi log và xử lý lỗi.
  * Sẵn sàng bước sang tuần tiếp theo với các nội dung nâng cao hơn.

