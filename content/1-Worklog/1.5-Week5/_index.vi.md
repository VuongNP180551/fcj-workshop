---
title: "Worklog Week 5"
date: 2025-10-06
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---


### Week 5 Objectives:

* Thực hành AWS Security Hub và đánh giá mức độ an toàn hệ thống.
* Quản lý VPC, EC2 và Lambda với Web-hooks và Tag cho tài nguyên.
* Tạo và quản lý IAM Users, Policies, Roles và thực hành Switch Role nâng cao.
* Thiết lập quyền hạn giới hạn và thử nghiệm các ràng buộc truy cập cho IAM user.
* Làm việc với CloudTrail, Athena và dữ liệu S3 mã hoá.
* Triển khai và quản lý EC2, S3, và IAM Role/Access Key.

### Tasks to be completed this week:
| Day | Task | Start Date | End Date | Reference |
| --- | ---- | ---------- | -------- | --------- |
| Mon | - Kích hoạt AWS Security Hub (Module 05-Lab18-02) <br> - Xem điểm đánh giá theo từng tiêu chí (Module 05-Lab18-03) <br> - Gỡ toàn bộ cấu hình Security Hub (Module 05-Lab18-04) | 06/10/2025 | 06/10/2025 | <https://000018.awsstudygroup.com/> |
| Tue | - Tạo VPC, Security Group và EC2 (Module 05-Lab22-2.1 đến 2.3) <br> - Cấu hình Slack Incoming Web-hooks (Module 05-Lab22-2.4) <br> - Gán Tag cho EC2 và tài nguyên (Module 05-Lab22-3) <br> - Gán Role cho Lambda (Module 05-Lab22-4) <br> - Thiết lập Stop/Start và kiểm tra kết quả (Module 05-Lab22-5.1 đến 6) <br> - Dọn dẹp tài nguyên (Module 05-Lab22-7) | 07/10/2025 | 07/10/2025 | <https://000022.awsstudygroup.com/> |
| Wed | - Quản lý thẻ (Tag) trên EC2 & tài nguyên AWS (Module 05-Lab27-2.1.1 đến 2.2) <br> - Tạo Resource Group (Module 05-Lab27-3) <br> - Xoá môi trường thử nghiệm (Module 05-Lab27-4) | 08/10/2025 | 08/10/2025 | <https://000027.awsstudygroup.com/> |
| Thu | - Tạo Users, Policies, Roles trong IAM (Module 05-Lab28-2.1 đến 4) <br> - Thử Switch Role & truy cập EC2 nhiều vùng (Module 05-Lab28-5.1 đến 5.2.5) <br> - Xoá cấu hình IAM (Module 05-Lab28-6) | 09/10/2025 | 09/10/2025 | <https://000028.awsstudygroup.com/> |
| Fri | - Tạo IAM User giới hạn quyền và kiểm thử giới hạn (Module 05-Lab30-3 đến 5) <br> - Dọn dẹp tài nguyên (Module 05-Lab30-6) | 10/10/2025 | 10/10/2025 | <https://000030.awsstudygroup.com/> |
| Sat | - Tạo Policy, Role, Group, User, thiết lập KMS, S3, CloudTrail, Athena và làm việc với dữ liệu mã hoá (Module 05-Lab33-2.1 đến 6) <br> - Xoá cấu hình liên quan (Module 05-Lab33-7) | 11/10/2025 | 11/10/2025 | <https://000033.awsstudygroup.com/> |
| Sun | - Quản lý IAM Group, User, Admin Role, Switch Role, giới hạn theo IP & thời gian (Module 05-Lab44) <br> - Tạo EC2, S3, IAM Role/Key rồi dọn tài nguyên (Module 05-Lab48) | 12/10/2025 | 12/10/2025 | <https://000044.awsstudygroup.com/> <br> <https://000048.awsstudygroup.com/> |

### Week 5 Results:

* **AWS Security Hub:**
  * Kích hoạt Security Hub, kiểm tra mức độ tuân thủ và xoá toàn bộ cấu hình thử nghiệm.

* **VPC, EC2 & Lambda:**
  * Hoàn thành triển khai VPC, EC2, Lambda cùng Web-hooks gửi thông báo về Slack.
  * Sử dụng Tag & Resource Group giúp quản lý tài nguyên thuận tiện hơn.

* **IAM Management:**
  * Tạo Users, Roles, Policies và thực hành Switch Role nâng cao.
  * Tạo user có giới hạn truy cập theo IP và thời gian, kiểm thử thành công.

* **CloudTrail, Athena & S3:**
  * Bật CloudTrail theo dõi hành động, truy vấn log bằng Athena, và làm việc với bucket mã hoá.

* **Resource Management:**
  * Xoá toàn bộ tài nguyên đã tạo nhằm tránh chi phí phát sinh.

* **Self-evaluation:**
  * Nắm chắc hơn về bảo mật AWS, IAM, quy trình giám sát và tự động hoá.
  * Sẵn sàng cho các bài học tuần tiếp theo liên quan đến bảo mật & tối ưu chi phí.
