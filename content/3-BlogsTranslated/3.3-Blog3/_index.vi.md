---
title: "Containers: Xây dựng container đa kiến trúc với GitHub Actions trên AWS"
date: 2025-12-09
weight: 1
chapter: false
pre: "<b> AWS Developer Tools Blog </b>"
---
## Containers: Xây dựng container đa kiến trúc với GitHub Actions trên AWS
**Translated by:** [Nguyen Phuc Vuong]

Blog này được viết bởi Zakiya Randall, Quản lý Tài khoản Kỹ thuật và đồng tác giả với Muru Bhaskaran, Kiến trúc sư Giải pháp Chuyên gia Cấp cao.

## Giới thiệu

Khi bối cảnh điện toán tiếp tục phát triển, ngày càng có sự nhấn mạnh về việc hỗ trợ nhiều kiến trúc điện toán đa dạng. Sự chuyển dịch này được thúc đẩy bởi nhu cầu về tính linh hoạt, hiệu quả và tối ưu hóa hiệu suất trên các nền tảng phần cứng khác nhau. Do đó, việc xây dựng các image container tương thích với nhiều kiến trúc (đa kiến trúc) ngày càng trở nên quan trọng đối với các nhà phát triển và tổ chức.

AWS CodeBuild là dịch vụ CI được quản lý hoàn toàn và hiện đã hỗ trợ các GitHub Actions runners dạng managed, cho phép người dùng cấu hình các dự án CodeBuild của họ để nhận các sự kiện công việc từ GitHub Actions. Bài đăng này trình bày giải pháp sử dụng GitHub, quy trình làm việc GitHub Actions và CodeBuild để xây dựng các image container gốc cho cả x86 và điện toán dựa trên AWS Graviton. Sau khi hoàn thành, các image đa kiến trúc sẽ được đẩy lên Amazon Elastic Container Registry (Amazon ECR).

## Tổng quan giải pháp

Sơ đồ kiến trúc tổng quan:

- Commit một thay đổi vào kho lưu trữ GitHub kích hoạt quy trình làm việc.
- Các runner CodeBuild cho cả hai kiến trúc được khởi động để xây dựng các image container.
- Mã được checkout từ kho lưu trữ GitHub.
- Thông tin xác thực được cấu hình để truy cập vào tài khoản AWS.
- Một role được sử dụng để đăng nhập vào Amazon ECR.
- Image đa kiến trúc được xây dựng với danh sách các image cho cả hai kiến trúc.

## Điều kiện tiên quyết

Để hoàn thành giải pháp này, bạn cần:

- Tài khoản AWS
- Giao diện Dòng lệnh Amazon (AWS CLI)
- Kho lưu trữ GitHub

## Hướng dẫn

### Tạo các file kho lưu trữ GitHub

Bạn cần tạo một kho lưu trữ GitHub để lưu trữ Dockerfile, index.html và file YAML quy trình làm việc GitHub Actions. Các file nên được commit vào thư mục gốc của kho lưu trữ.

**index.html**: Một file HTML đơn giản hiển thị thông báo về containers.

**Dockerfile**: Sử dụng image nginx từ public ECR, copy file index.html vào container, mở port 8080 và chạy nginx.

### Tạo hai dự án CodeBuild

Tạo hai dự án CodeBuild cho kiến trúc x86 và arm64 với cấu trúc đặt tên `<project-name>-x86` và `<project-name>-arm64`. Sử dụng phương thức xác thực OAuth để kết nối với kho lưu trữ GitHub và chọn image môi trường phù hợp với từng kiến trúc. CodeBuild sẽ ghi đè Buildspec để sử dụng các lệnh thiết lập runner.

### Tạo kho lưu trữ Amazon ECR

Tạo một kho lưu trữ Amazon ECR để lưu trữ các image container x86 và arm64 bằng lệnh AWS CLI:


### Tạo IAM Role và Policy

1. Tạo một policy với quyền `AllowPushPull` và `AllowLogin` cho kho lưu trữ ECR.
2. Tạo Identity Provider với OpenID Connect cho GitHub Actions.
3. Tạo một role với Web Identity, gắn policy vừa tạo, chỉ định tổ chức GitHub và kho lưu trữ của bạn.

### Cấu hình GitHub Actions Secrets

Trong kho lưu trữ GitHub, tạo các secret:

- `AWS_ROLE_ARN` – ARN của role AWS vừa tạo
- `AWS_REGION` – Vùng AWS của các tài nguyên

### Chuẩn bị quy trình làm việc GitHub Actions

Tạo file YAML trong thư mục `.github/workflows` định nghĩa các công việc xây dựng:

- Sử dụng matrix với `arch: [arm64, x86]`
- `runs-on` tham chiếu tới dự án CodeBuild tương ứng
- Checkout repository, cấu hình AWS credentials, login Amazon ECR
- Extract Docker metadata, build và push Docker image
- Tạo manifest đa kiến trúc từ các image x86 và arm64

### Kiểm tra giải pháp

- Thay đổi thông báo trong `index.html` và commit lên nhánh main.
- Các workflow GitHub Actions sẽ kích hoạt, CodeBuild runner sẽ thực thi các công việc cho cả hai kiến trúc.
- Kiểm tra trạng thái build trên GitHub Actions và CodeBuild.
- Kiểm tra kho lưu trữ Amazon ECR, các image x86 và arm64 sẽ được cập nhật.

### Dọn dẹp

Để tránh chi phí phát sinh:

- Xóa các dự án CodeBuild:
    * aws codebuild delete-project --name <project-name>-x86
    * aws codebuild delete-project --name <project-name>-arm64
- Xóa kho lưu trữ ECR:
    * aws ecr delete-repository --repository-name <repository-name> --forceaws ecr delete-repository --repository-name <repository-name> --force

## Kết luận

Bài đăng trình bày cách tích hợp GitHub Actions với AWS CodeBuild để xây dựng các image đa kiến trúc và lưu trữ chúng trong Amazon ECR. Các image có thể được truy xuất bởi máy tính x86 hoặc Amazon EC2 AWS Graviton. CodeBuild cung cấp tài nguyên và hướng dẫn chi tiết để triển khai runner, giúp cải thiện các pipeline CI/CD.

Để tìm hiểu thêm về điện toán Graviton, bạn có thể tham khảo trang web AWS.
