---
title: "Worklog Tuần 4"
date: 2025-09-29
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---


### Mục tiêu tuần 4:

* Thực hành triển khai AWS Backup nâng cao và cấu hình hệ thống thông báo.
* Thực hiện quy trình di chuyển máy ảo từ On-Premises lên AWS thông qua AMI.
* Quản lý nâng cao đối với S3, Storage Gateway và File Shares.
* Xây dựng hệ thống File System Multi-AZ bằng SSD & HDD, theo dõi hiệu năng và quản lý người dùng.
* Quản lý website tĩnh trên S3, CloudFront, versioning, replication và thực hiện dọn dẹp tài nguyên.

### Kế hoạch công việc trong tuần:
| Ngày | Công việc | Bắt đầu | Kết thúc | Tài nguyên |
| --- | ---------- | -------- | -------- | --------- |
| Thứ 2 | - Tạo Bucket S3 (Module 04-Lab13-02.1) <br> - Triển khai hạ tầng Backup (Module 04-Lab13-02.2) <br> - Thiết lập Backup Plan (Module 04-Lab13-03) <br> - Cấu hình thông báo (Module 04-Lab13-04) | 29/09/2025 | 29/09/2025 | 000013, 000014 |
| Thứ 3 | - Thử phục hồi dữ liệu (Module 04-Lab13-05) <br> - Dọn dẹp tài nguyên Backup (Module 04-Lab13-06) | 30/09/2025 | 30/09/2025 | 000013, 000014 |
| Thứ 4 | - Làm việc với VMWare Workstation (Module 04-Lab14-01) <br> - Xuất VM On-Premises (Module 04-Lab14-02.1) <br> - Tải VM lên AWS (Module 04-Lab14-02.2) <br> - Import VM vào AWS (Module 04-Lab14-02.3) <br> - Khởi tạo EC2 từ AMI (Module 04-Lab14-02.4) | 01/10/2025 | 01/10/2025 | 000024, 000025 |
| Thứ 5 | - Quản lý ACL của S3 Bucket (Module 04-Lab14-03.1) <br> - Xuất VM từ Instance (Module 04-Lab14-03.2) <br> - Xóa tài nguyên VM & AWS (Module 04-Lab14-05) | 02/10/2025 | 02/10/2025 | 000024, 000025 |
| Thứ 6 | - Tạo Storage Gateway (Module 04-Lab24-2.1) <br> - Tạo File Shares (Module 04-Lab24-2.2) <br> - Mount File Shares vào máy On-Premises (Module 04-Lab24-2.3) <br> - Dọn dẹp tài nguyên (Module 04-Lab24-3) | 03/10/2025 | 03/10/2025 | 000024 |
| Thứ 7 | - Tạo hệ thống File System Multi-AZ SSD & HDD (Module 04-Lab25-2.2 & 2.3) <br> - Tạo File Shares, kiểm thử & giám sát hiệu năng (Module 04-Lab25-3, 4, 5) <br> - Bật deduplication, shadow copies, quản lý phiên người dùng & quota, mở rộng thông lượng & dung lượng (Module 04-Lab25-6 đến 12) | 04/10/2025 | 04/10/2025 | 000024 |
| Chủ Nhật | - Xóa môi trường Multi-AZ (Module 04-Lab25-13) <br> - Tạo bucket, tải dữ liệu, triển khai website tĩnh, CloudFront, versioning, replication và dọn dẹp (Module 04-Lab57-2.1 đến 11) | 05/10/2025 | 05/10/2025 | 000057 |

### Thành quả đạt được trong tuần:

* **AWS Backup nâng cao:**
  * Hoàn tất triển khai Backup Plan, thiết lập thông báo và kiểm thử phục hồi dữ liệu.
  * Dọn dẹp toàn bộ tài nguyên đúng quy trình.

* **Quản lý máy ảo & AMI:**
  * Xuất thành công VM từ môi trường On-Premises, tải lên và chuyển đổi sang dạng AMI trên AWS.
  * Tạo EC2 từ AMI và làm việc với ACL của S3 Bucket.
  * Loại bỏ sạch tài nguyên sau khi hoàn tất.

* **Storage Gateway & Multi-AZ File System:**
  * Thiết lập Storage Gateway, cấu hình File Shares và gắn vào hệ thống On-Premises.
  * Xây dựng Multi-AZ File System sử dụng SSD & HDD, kiểm thử hiệu năng và theo dõi hệ thống.
  * Quản lý người dùng, shadow copy, quota và mở rộng cấu hình.

* **S3 & CloudFront:**
  * Tạo bucket, tải dữ liệu và triển khai website tĩnh.
  * Tích hợp CloudFront, bật versioning, replication và dọn dẹp tài nguyên.

* **Tự đánh giá:**
  * Thành thạo hơn trong các tác vụ nâng cao của Backup, Storage Gateway, Multi-AZ, AMI và S3/CloudFront.
  * Tuân thủ tốt quy trình quản lý chi phí bằng cách dọn dẹp đúng cách.
  * Sẵn sàng bước vào tuần tiếp theo với nội dung về bảo mật và tối ưu chi phí.
