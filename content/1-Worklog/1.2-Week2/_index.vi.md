

### Mục tiêu tuần 2

* Nắm bắt cách xây dựng mô hình mạng trong AWS với VPC, Subnet, Route Table, Internet Gateway, NAT Gateway và các lớp bảo mật.
* Khởi tạo EC2 ở các subnet khác nhau và đánh giá khả năng kết nối.
* Thiết lập môi trường Hybrid DNS thông qua Route 53 Resolver.
* Tìm hiểu hoạt động và triển khai VPC Peering cùng AWS Transit Gateway nhằm kết nối liên VPC.

### Danh sách công việc trong tuần

| Thứ | Công việc | Bắt đầu | Hoàn thành | Tài liệu |
| --- | --------- | -------- | ----------- | -------- |
| 2 | - Giới thiệu Amazon VPC & VPN Site-to-Site (Module 02-Lab03-01) <br> - Subnet cơ bản (Module 02-Lab03-01.1) <br> - Route Table (Module 02-Lab03-01.2) <br> - Internet Gateway (Module 02-Lab03-01.3) <br> - NAT Gateway (Module 02-Lab03-01.4) | 15/09/2025 | 15/09/2025 | https://000003.awsstudygroup.com/ |
| 3 | - Cấu hình Security Group (Module 02-Lab03-02.1) <br> - Network ACLs (Module 02-Lab03-02.2) <br> - Quan sát tổng thể tài nguyên VPC (Module 02-Lab03-02.3) | 16/09/2025 | 16/09/2025 | https://000003.awsstudygroup.com/ |
| 4 | - Tạo VPC mới (Module 02-Lab03-03.1) <br> - Tạo Subnet (Module 02-Lab03-03.2) <br> - Gắn Internet Gateway (Module 02-Lab03-03.3) <br> - Tạo Route Table phục vụ truy cập Internet (Module 02-Lab03-03.4) <br> - Tạo Security Group cần thiết (Module 02-Lab03-03.5) | 17/09/2025 | 17/09/2025 | https://000010.awsstudygroup.com/ |
| 5 | - Tạo EC2 trong Subnet (Module 02-Lab03-04.1) <br> - Kiểm tra khả năng giao tiếp (Module 02-Lab03-04.2) <br> - Tạo NAT Gateway (Module 02-Lab03-04.3) <br> - Thiết lập EC2 Instance Connect Endpoint (Module 02-Lab03-04.5) | 18/09/2025 | 18/09/2025 | https://000010.awsstudygroup.com/ |
| 6 | - Cấu hình Hybrid DNS với Route 53 Resolver (Module 02-Lab10-01) <br> - Tạo Key Pair (Module 02-Lab10-02.1) <br> - Khởi tạo CloudFormation (Module 02-Lab10-02.2) <br> - Cấu hình SG (Module 02-Lab10-02.3) <br> - Kết nối RDGW (Module 02-Lab10-03) | 19/09/2025 | 19/09/2025 | https://000019.awsstudygroup.com/ |
| 7 | - Tạo Outbound Endpoint (Module 02-Lab10-05.1) <br> - Tạo Resolver Rules (Module 02-Lab10-05.2) <br> - Tạo Inbound Endpoints (Module 02-Lab10-05.3) <br> - Kiểm tra DNS (Module 02-Lab10-05.4) <br> - Dọn dẹp tài nguyên DNS (Module 02-Lab10-06) | 20/09/2025 | 20/09/2025 | https://000019.awsstudygroup.com/ |
| CN | - Giới thiệu VPC Peering (Module 02-Lab19-01) <br> - Tạo CloudFormation Templates (Module 02-Lab19-02.1) <br> - Cấu hình Security Group (Module 02-Lab19-02.2) <br> - Tạo EC2 instance (Module 02-Lab19-02.3) <br> - Cập nhật Network ACLs (Module 02-Lab19-03) <br> - Tạo kết nối peering (Module 02-Lab19-04) <br> - Chỉnh sửa Route Tables (Module 02-Lab19-05) <br> - Bật Cross-Peer DNS (Module 02-Lab19-06) <br> - Dọn dẹp tài nguyên (Module 02-Lab19-07) <br> - Thiết lập AWS Transit Gateway (Module 02-Lab20-01 → 20-07) | 21/09/2025 | 21/09/2025 | https://000020.awsstudygroup.com/ |

### Kết quả đạt được trong tuần 2

* **Thiết lập hệ thống mạng AWS**
  * Hoàn thành cấu hình VPC gồm các subnet, route table, IGW, NAT Gateway và lớp bảo mật SG/NACL.
  * Khởi tạo EC2 trong cả subnet công cộng và riêng tư, kiểm chứng tuyến kết nối hoạt động đúng.
  * Áp dụng EC2 Instance Connect Endpoint để truy cập tiện lợi hơn.

* **Triển khai Hybrid DNS**
  * Tạo Key Pair, xây dựng template CloudFormation và cấu hình Security Group.
  * Kết nối thành công đến RDGW.
  * Tạo đầy đủ Outbound/Inbound Endpoints, áp dụng Resolver Rules và kiểm tra sample queries.
  * Dọn dẹp toàn bộ tài nguyên DNS sau khi thử nghiệm.

* **VPC Peering & AWS Transit Gateway**
  * Tạo và cấu hình Peering, cập nhật bảng định tuyến và bật Cross-VPC DNS.
  * Hoàn thiện cấu hình Transit Gateway, tạo attachments và xây dựng route tables.
  * Xoá toàn bộ môi trường lab để tránh chi phí phát sinh.

* **Đánh giá tổng quan**
  * Hiểu sâu hơn về kiến trúc mạng AWS và các cơ chế kết nối giữa các VPC.
  * Rèn luyện đầy đủ quy trình triển khai – kiểm thử – dọn dẹp.
  * Sẵn sàng chuyển sang các nội dung nâng cao tiếp theo.
