---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}
# Nhật ký công việc Tuần 9 (Week 9 Worklog)

### Mục tiêu tuần 9:

- Tìm hiểu các nguyên lý cơ bản về điện toán không máy chủ (Serverless Computing) trên AWS.
- Làm quen với AWS Lambda và Amazon API Gateway.
- Thực hành tạo và triển khai các hàm AWS Lambda.
- Hiểu cách xây dựng các API không máy chủ mà không cần quản lý máy chủ.

### Các công việc cần triển khai trong tuần này:

| Ngày | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| **T2** | - Ôn tập các khái niệm Amazon CloudWatch và AWS CloudTrail đã học ở tuần trước.<br>- Tìm hiểu cơ bản về Điện toán không máy chủ (Serverless Computing) và các ưu điểm của nó.<br>- Nghiên cứu vai trò của AWS Lambda trong kiến trúc Serverless. | 09/11/2026 | 10/11/2026 | [AWS Study Group - Introduce](https://aws.amazon.com/what-is/serverless-computing/) |
| **T3** | - Tìm hiểu kiến trúc và mô hình thực thi của AWS Lambda.<br>- Tạo Lambda Functions bằng Python hoặc Node.js.<br>- Kiểm tra Lambda Functions bằng Test Events (Sự kiện kiểm tra). | 10/11/2026 | 11/11/2026 | [AWS Study Group - Lambda Function](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html) |
| **T4** | - Tìm hiểu Amazon API Gateway.<br>- Tạo REST API tích hợp với AWS Lambda.<br>- Kiểm tra các yêu cầu API (API requests) bằng trình duyệt hoặc Postman. | 12/11/2026 | 12/11/2026 | [AWS Study Group - API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-tutorials.html) |
| **T5** | - Tìm hiểu cách AWS Lambda tích hợp với các dịch vụ như Amazon S3 và Amazon CloudWatch.<br>- Cấu hình Lambda Triggers (Trình kích hoạt Lambda).<br>- Giám sát quá trình thực thi Lambda thông qua CloudWatch Logs. | 13/11/2026 | 13/11/2026 | [AWS Study Group - Event Source](https://docs.aws.amazon.com/AmazonS3/latest/userguide/olap-examples.html) |
| **T6** | - Xem xét lại ứng dụng Serverless đã hoàn thiện.<br>- Khắc phục các sự cố triển khai (nếu có).<br>- Tổng hợp kiến thức đã học và hoàn thành bài thực hành Tuần 10. | 14/11/2026 | 15/11/2026 | [AWS Study Group - Monitoring](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-aws-serverless-service.html) |


### Kết quả đạt được tuần 9:

- Nắm vững các nguyên lý của điện toán không máy chủ (Serverless Computing) cùng những lợi ích vận hành khi triển khai ứng dụng mà không cần quản lý cơ sở hạ tầng bên dưới.
- Tìm hiểu các thành phần nền tảng trong kiến ​​trúc serverless của AWS, bao gồm:
  * AWS Lambda
  * Amazon API Gateway
  * Các trình kích hoạt sự kiện (Event Triggers)
  * Amazon CloudWatch Logs
- Thực hiện thành công việc viết mã, cấu hình và triển khai các hàm AWS Lambda.
- Xây dựng kiến ​​trúc RESTful API hoàn chỉnh thông qua việc tích hợp liền mạch Amazon API Gateway với các tiến trình Lambda ở phía backend.
- Nắm vững cơ chế của kiến ​​trúc hướng sự kiện (event-driven architecture), hiểu rõ cách các hàm Lambda được kích hoạt linh hoạt bởi API Gateway và các dịch vụ AWS khác.
- Tích lũy kinh nghiệm thực tế trong việc thiết lập các trình kích hoạt sự kiện, đồng thời theo dõi quá trình thực thi và hiệu suất của hàm thông qua Amazon CloudWatch Logs.
- Hoàn thành tất cả các bài tập thực hành về AWS Lambda và Amazon API Gateway trong chương trình đào tạo "Cloud Journey".
- Nâng cao năng lực thực tiễn trong việc phát triển ứng dụng serverless, hiểu sâu hơn về cách các dịch vụ serverless của AWS tương tác với nhau để tạo nên những giải pháp mạnh mẽ, ứng dụng được trong thực tế.

