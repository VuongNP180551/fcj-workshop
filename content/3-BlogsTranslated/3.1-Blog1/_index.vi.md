---
title: "Chọn Tùy Chọn Thực Thi Phù Hợp cho Sản Phẩm SaaS của Bạn trên AWS Marketplace"
date: 2025-03-28
weight: 1
chapter: false
---

# Chọn Tùy Chọn Thực Thi Phù Hợp cho Sản Phẩm SaaS của Bạn trên AWS Marketplace
**Tác giả:**  
Pawan Kumar, Quản lý Tài khoản Kỹ thuật tại Amazon Web Services

**Dịch bởi:** [Nguyễn Phúc Vương]

**Ngày:** 28 tháng 3, 2025

Các nhà bán hàng trên AWS Marketplace, các nhà cung cấp phần mềm độc lập (ISV), và các đối tác tư vấn (CP) cần cung cấp các tùy chọn thực thi khi ra mắt sản phẩm Phần mềm dưới dạng Dịch vụ (SaaS) trên AWS Marketplace. Việc chọn đúng tùy chọn thực thi là rất quan trọng. Nó ảnh hưởng đến cách khách hàng truy cập sản phẩm của bạn và có thể tác động đáng kể đến trải nghiệm của họ. Hãy cùng tìm hiểu các tùy chọn thực thi có sẵn để giúp bạn đưa ra lựa chọn thông minh cho sản phẩm SaaS của mình.

## Yêu cầu tiên quyết

Trước khi chọn tùy chọn thực thi, bạn phải được đăng ký làm nhà bán hàng trên AWS Marketplace. Để biết thêm thông tin, xem [Đăng ký làm Nhà bán hàng AWS Marketplace](#) trong Hướng dẫn Nhà bán hàng AWS Marketplace.

## Các Tùy Chọn Thực Thi

AWS Marketplace cho phép bạn chọn hai tùy chọn thực thi khi liệt kê sản phẩm SaaS. Tùy chọn thực thi quyết định trải nghiệm của khách hàng sau khi đăng ký sản phẩm của bạn trên AWS Marketplace.

### URL Thực Thi Mặc Định
Tùy chọn này cho phép bạn thiết kế và quản lý toàn bộ trải nghiệm đăng ký. Nó phù hợp với các sản phẩm SaaS không yêu cầu tài nguyên bổ sung trong tài khoản AWS của khách hàng. Các chi tiết chính bao gồm:

- Khách hàng được chuyển hướng đến trang đăng ký sản phẩm của bạn sau khi đăng ký.
- Bạn, với tư cách là nhà bán hàng, kiểm soát toàn bộ trải nghiệm đăng ký và cung cấp các bước để khách hàng truy cập sản phẩm.

### SaaS Quick Launch
Tùy chọn này phù hợp nếu sản phẩm SaaS của bạn yêu cầu triển khai các tài nguyên AWS trong tài khoản của khách hàng. Ví dụ, các nhà bán hàng triển khai vai trò AWS Identity and Access Management, cơ sở dữ liệu, hoặc agent trong tài khoản AWS của khách hàng có thể đơn giản hóa trải nghiệm đăng ký. Các chi tiết chính bao gồm:

- SaaS Quick Launch sử dụng tích hợp AWS CloudFormation stack để triển khai tài nguyên với tối thiểu thao tác chuyển đổi ngữ cảnh cho khách hàng.
- Bí mật triển khai có thể được lưu trong AWS Secrets Manager của khách hàng và sử dụng bởi AWS CloudFormation trong quá trình triển khai, tránh việc khách hàng phải sao chép và dán các tham số triển khai.
- Nó cung cấp hướng dẫn từng bước, bao gồm xác minh quyền truy cập tích hợp, để đảm bảo khách hàng có các thông tin xác thực AWS cần thiết.
- Các sản phẩm sử dụng SaaS Quick Launch hiển thị huy hiệu Quick Launch trong phần mô tả.

Để biết thêm thông tin, xem [Kích hoạt SaaS Quick Launch](#).

## Kết Luận và Bước Tiếp Theo

Bài viết này đã thảo luận về hai tùy chọn thực thi có sẵn cho các sản phẩm SaaS trên AWS Marketplace. Sau khi chọn tùy chọn thực thi phù hợp với yêu cầu của bạn, bạn có thể tiến hành liệt kê sản phẩm SaaS của mình trên AWS Marketplace. Các tài nguyên sau đây có thể hữu ích:

- [Thực hành: Tạo Danh sách SaaS](#)
- [Thực hành: Tích hợp SaaS của Bạn](#)
- [Thực hành: Kích hoạt SaaS Quick Launch](#)
- [Xác minh Danh sách SaaS của Bạn trên AWS Marketplace](#)
- [Cập nhật Hiển thị Sản phẩm](#)

## Về Tác Giả

Pawan Kumar là Quản lý Tài khoản Kỹ thuật tại Amazon Web Services, chuyên về các giải pháp AWS Marketplace và kiến trúc serverless. Ông phát triển các chiến lược sáng tạo để giải quyết các thách thức phức tạp của khách hàng và thúc đẩy việc áp dụng điện toán đám mây trong các ngành. Ngoài công việc, Pawan thích chơi cricket và theo dõi các giải đấu quốc tế.

**TAGS:** AWS Marketplace, Thực tiễn Tốt nhất, Cơ bản (100), SaaS, Phần mềm
