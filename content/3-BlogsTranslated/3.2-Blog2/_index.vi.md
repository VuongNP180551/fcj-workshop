---
title: "Xây dựng và Gỡ lỗi các ứng dụng .NET Lambda với .NET Aspire (Phần 1)"
date: 2025-03-03
weight: 1
chapter: false
pre: "<b> AWS Developer Tools Blog </b>"
---


## Xây dựng và Gỡ lỗi các ứng dụng .NET Lambda với .NET Aspire (Phần 1)
**Translated by:** [Nguyen Phuc Vuong]


## Tác giả
Norm Johanson | 03 MAR 2025 | in .NET, AWS Lambda  
[Permalink](https://github.com/aws/integrations-on-dotnet-aspire-for-aws/issues/17)

---

## Giới thiệu
Trong một bài đăng gần đây, chúng tôi đã đưa ra một số thông tin cơ bản về .NET Aspire và giới thiệu các tích hợp AWS của chúng tôi với .NET Aspire để tích hợp AWS vào vòng lặp nội bộ phát triển .NET cho việc xây dựng ứng dụng. Các tích hợp bao gồm cách cung cấp tài nguyên ứng dụng với AWS CloudFormation hoặc Bộ công cụ Phát triển Đám mây AWS (AWS CDK) và sử dụng Amazon DynamoDB cục bộ cho phát triển cục bộ. Những tính năng này có thể giữ các nhà phát triển .NET trong các môi trường phát triển mà họ làm việc hiệu quả nhất.

AWS Lambda có mô hình lập trình riêng để phản hồi các sự kiện, và chúng tôi thường xuyên được hỏi cách chạy và gỡ lỗi các hàm Lambda cục bộ; nghĩa là, về cơ bản, cách gỡ lỗi F5 một tập hợp các hàm Lambda tạo nên một ứng dụng phi máy chủ. Hôm nay chúng tôi đã phát hành một bản xem trước dành cho nhà phát triển để hỗ trợ phát triển Lambda cục bộ cung cấp tính năng này trong một trải nghiệm theo thành ngữ .NET.

---

## Hỗ trợ Lambda mới
Với sự hỗ trợ Lambda mới, bạn có thể sử dụng máy chủ ứng dụng .NET Aspire để điều phối các hàm Lambda tạo nên các ứng dụng phi máy chủ của bạn. Khi máy chủ ứng dụng được khởi chạy từ Visual Studio, tất cả các hàm Lambda được kết nối với trình gỡ lỗi. Ngoài việc kết nối các hàm Lambda với máy chủ ứng dụng, các hàm cũng có thể được điều phối thông qua một trình giả lập Cổng API để cung cấp trải nghiệm đầy đủ về việc gọi các hàm Lambda thông qua một API REST.

### Bản xem trước dành cho Nhà phát triển
Các tính năng Lambda của chúng tôi hiện đang trong bản xem trước dành cho nhà phát triển. Để biểu thị trạng thái xem trước, các API Lambda trong gói Aspire.Hosting.AWS của chúng tôi đã được đánh dấu bằng thuộc tính .NET YêuCầuTínhNăngXemTrước. Để sử dụng API Lambda, bạn cần chọn tham gia các tính năng xem trước; nếu không, một lỗi biên dịch sẽ được kích hoạt.

Bạn có thể chọn tham gia các tính năng xem trước Lambda bằng cách thêm dòng sau vào đầu tệp Program.cs của máy chủ ứng dụng:

#pragma warning disable CA2252 // Chọn tham gia các tính năng xem trước

Một vấn đề đã biết với bản xem trước dành cho nhà phát triển là Môi trường Phát triển Tích hợp Rider từ JetBrains không thể khởi động các hàm Lambda được định nghĩa trong một thư viện lớp. Các hàm Lambda được viết dưới dạng tệp thực thi, cũng được gọi là sử dụng các câu lệnh cấp cao nhất, sẽ hoạt động không có vấn đề gì trong Rider. Nhóm Rider đã thực hiện một bản sửa lỗi giải quyết vấn đề thư viện lớp Lambda, bản sửa lỗi này sẽ có sẵn trong một bản phát hành sắp tới.

---

## Bắt đầu với .NET Aspire và Lambda

Để bắt đầu sử dụng .NET Aspire với Lambda, hãy xem qua cách bạn có thể kích hoạt .NET Aspire cho một dự án .NET Lambda hiện có. Trong ví dụ, giả sử tôi có dự án .NET Lambda tên "LambdaWebCalculator", là tập hợp các hàm Lambda được hiển thị dưới dạng API REST thông qua Cổng API Amazon.

### Code ví dụ cho Lambda
using amazon.lambda.apigatewayevents;  
using amazon.lambda.core;

[assembly: lambdaserializer(typeof(amazon.lambda.serialization.systemtextjson.defaultlambdajsonserializer))]

namespace lambdawebcalculator;

public class functions  
{  
public apigatewayhttpapiv2proxyresponse addfunctionhandler(apigatewayhttpapiv2proxyrequest request, ilambdacontext context)  
{  
context.logger.logdebug("starting adding operation");    
var x = (int)convert.changetype(request.pathparameters["x"], typeof(int));  
var y = (int)convert.changetype(request.pathparameters["y"], typeof(int));  
var sum = x + y;  
context.logger.loginformation("adding {x} with {y} is {sum}", x, y, sum);  
var response = new apigatewayhttpapiv2proxyresponse  
{  
statuscode = 200,  
headers = new dictionary<string,string> { {"content-type", "application/json"} },  
body = sum.tostring()  
};  
return response;  
}  
... // các hàm minus, multiply, divide tương tự  
}

---

## Thiết lập dự án máy chủ ứng dụng .NET Aspire
1. Thêm dự án mới sử dụng mẫu Máy chủ Ứng dụng .NET Aspire, đặt tên <Tên-Giải-Pháp>.AppHost.
2. Thêm tham chiếu NuGet `Aspire.Hosting.AWS` phiên bản 9.1.4 trở lên.
3. Thêm tham chiếu dự án Lambda vào AppHost.
4. Trong Program.cs của AppHost, thêm #pragma và đăng ký các hàm Lambda với AddAWSLambdaFunction:

#pragma warning disable CA2252  
var builder = distributedapplication.createbuilder(args);  
builder.addawslambdafunction<projects.lambdawebcalculator>("addfunction", lambdahandler:"lambdawebcalculator::lambdawebcalculator.functions::addfunctionhandler");  
builder.addawslambdafunction<projects.lambdawebcalculator>("hamtru", lambdahandler:"lambdawebcalculator::lambdawebcalculator.functions::minusfunctionhandler");  
builder.addawslambdafunction<projects.lambdawebcalculator>("hamnhan", lambdahandler:"lambdawebcalculator::lambdawebcalculator.functions::multiplyfunctionhandler");  
builder.addawslambdafunction<projects.lambdawebcalculator>("hamchia", lambdahandler:"lambdawebcalculator::lambdawebcalculator.functions::dividefunctionhandler");

builder.build().run();

5. Đặt AppHost làm dự án khởi động và nhấn F5 để chạy trình gỡ lỗi.
6. Từ bảng điều khiển Aspire, các hàm Lambda được liệt kê như tài nguyên và trình giả lập Lambda. Nhấn biểu tượng gỡ lỗi để chạy.
7. Điểm dừng có thể được đặt trong các hàm Lambda để debug.

---

## Giả lập Cổng API
- Sử dụng AddAWSAPIGatewayEmulator và WithReference để map các hàm Lambda với các route.
- Ví dụ, AddFunction mapped với HTTP GET tại /add/{x}/{y}. Khi gọi http://localhost:<port>/add/1/2, hàm AddFunction sẽ chạy trong debugger.

#pragma warning disable CA2252  
var builder = distributedapplication.createbuilder(args);

var addfunction = builder.addawslambdafunction<projects.lambdawebcalculator>("addfunction", lambdahandler:"lambdawebcalculator::lambdawebcalculator.functions::addfunctionhandler");  
var minusfunction = builder.addawslambdafunction<projects.lambdawebcalculator>("hamtru", lambdahandler:"lambdawebcalculator::lambdawebcalculator.functions::minusfunctionhandler");  
var multiplyfunction = builder.addawslambdafunction<projects.lambdawebcalculator>("hamnhan", lambdahandler:"lambdawebcalculator::lambdawebcalculator.functions::multiplyfunctionhandler");  
var dividefunction = builder.addawslambdafunction<projects.lambdawebcalculator>("hamchia", lambdahandler:"lambdawebcalculator::lambdawebcalculator.functions::dividefunctionhandler");

builder.addawsapigatewayemulator("trinhgialapcongapi", aspire.hosting.aws.lambda.apigatewaytype.httpv2)  
.withreference(addfunction, aspire.hosting.aws.lambda.method.get, "/add/{x}/{y}")  
.withreference(minusfunction, aspire.hosting.aws.lambda.method.get, "/minus/{x}/{y}")  
.withreference(multiplyfunction, aspire.hosting.aws.lambda.method.get, "/multiply/{x}/{y}")  
.withreference(dividefunction, aspire.hosting.aws.lambda.method.get, "/divide/{x}/{y}");

builder.build().run();

---

## Truy cập Nhật ký
- Xem logs từ hàm Lambda trong bảng điều khiển Aspire.
- Sử dụng LambdaFunctionOptions để chỉnh mức log và format JSON:

var addfunction = builder.addawslambdafunction<projects.lambdawebcalculator>("addfunction", lambdahandler:"lambdawebcalculator::lambdawebcalculator.functions::addfunctionhandler", options: new lambdafunctionoptions { applicationloglevel = applicationloglevel.debug, logformat = logformat.json });

---

## Kết nối với AWS
- Sử dụng AddAWSSDKConfig để cấu hình AWS SDK cho .NET, kết hợp với WithReference:

var builder = distributedapplication.createbuilder(args);  
var awsconfig = builder.addawssdkconfig().withregion(regionendpoint.uswest2);  
builder.addawslambdafunction<projects.readdynamodbexecutable>("hamreaddynamodb", lambdahandler:"readdynamodbexecutable").withreference(awsconfig);

---

## Kết luận
Với tích hợp Lambda và .NET Aspire, bạn có thể chạy và gỡ lỗi các hàm Lambda theo thành ngữ .NET một cách dễ dàng. Chỉ cần sao chép/pull repo và debug ngay lập tức. Kết hợp với CloudFormation và DynamoDB cục bộ cho phát triển backend.

Bản đăng blog này là **Phần 1**; Phần 2 sẽ hướng dẫn kết hợp mô hình lập trình .NET Aspire với các thành phần bổ sung và best practices.

Kho lưu trữ chính: [GitHub](https://github.com/aws/integrations-on-dotnet-aspire-for-aws/issues/17)  
