---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}
# Nhật ký công việc Tuần 7 (Week 7 Worklog)

### Mục tiêu tuần 7:

- Tìm hiểu các nguyên lý cơ bản về Amazon CloudWatch và AWS CloudTrail.
- Hiểu cách giám sát các tài nguyên AWS và thu thập nhật ký hệ thống (system logs).
- Thực hành tạo các cảnh báo (alarms) và bảng điều khiển (dashboards) trên CloudWatch.
- Tìm hiểu cách CloudTrail ghi lại các hoạt động của người dùng và các lệnh gọi API phục vụ mục đích kiểm toán.

### Các công việc cần triển khai trong tuần này:

| Ngày | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| **T2** | - Ôn lại cách thức hoạt động của Load Balancer và Auto Scaling Group đã được học trong tuần trước.<br>- Tìm hiểu cơ bản về Amazon CloudWatch và AWS CloudTrail.<br>- Hiểu tầm quan trọng của việc giám sát và ghi nhật ký (logging) trong môi trường đám mây. | 26/10/2026 | 27/10/2026 | [AWS Study Group - Introduce](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/cloudtrail-or-cloudwatch.html) |
| **T3** | - Tìm hiểu về CloudWatch Metrics, Logs và Dashboards.<br>- Thực hành giám sát hiệu suất của EC2 instance.<br>- Tạo các CloudWatch Dashboards tùy chỉnh. | 27/10/2026 | 28/10/2026 | [AWS Study Group - Create Dashboard](https://aws.amazon.com/vi/cloudwatch/getting-started/) |
| **T4** | - Cấu hình CloudWatch Alarms dựa trên mức sử dụng CPU và bộ nhớ.<br>- Kiểm tra thông báo cảnh báo bằng Amazon SNS.<br>- Xem xét trạng thái cảnh báo và các số liệu (metrics). | 29/10/2026 | 29/10/2026 | [AWS Study Group - Create Alarm](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/US_AlarmAtThresholdEC2.html) |
| **T5** | - Tìm hiểu về AWS CloudTrail.<br>- Kích hoạt CloudTrail và xem xét các hoạt động API được ghi lại.<br>- Phân tích các hành động của người dùng và sự kiện tài khoản thông qua CloudTrail logs. | 30/10/2026 | 30/10/2026 | [AWS Study Group - CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) |
| **T6** | - Xem xét lại các cấu hình giám sát và ghi nhật ký.<br>- Xác minh CloudWatch dashboards, alarms và CloudTrail logs.<br>- Tổng hợp kiến thức đã học và hoàn thành các bài thực hành Tuần 9. | 31/10/2026 | 01/11/2026 | [AWS Study Group - Clean Up](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/monitoring-on-aws-how-to-choose.html) |


### Kết quả đạt được tuần 7:

- Nhận thức được vai trò then chốt của việc giám sát (monitoring) và ghi nhật ký (logging) trong việc duy trì các môi trường đám mây mạnh mẽ, đáng tin cậy và an toàn.
- Khám phá các tính năng cốt lõi của Amazon CloudWatch, tập trung cụ thể vào:
  * Metrics (Số liệu)
  * Logs (Nhật ký)
  * Dashboards (Bảng điều khiển)
  * Alarms (Cảnh báo)
- Chủ động giám sát các Amazon EC2 instance bằng cách sử dụng CloudWatch Metrics và thiết kế các bảng điều khiển tùy chỉnh để trực quan hóa hiệu suất theo thời gian thực.
- Thiết lập CloudWatch Alarms để theo dõi mức sử dụng tài nguyên, tích hợp với Amazon SNS để kích hoạt cảnh báo tự động bất cứ khi nào hệ thống vượt quá các ngưỡng đã định.
- Nắm vững chức năng cốt lõi của AWS CloudTrail, đặc biệt là khả năng ghi nhận các yêu cầu API và theo dõi tương tác của người dùng trên toàn bộ hệ sinh thái AWS.
- Phân tích nhật ký sự kiện CloudTrail để hiểu rõ cách các hoạt động của tài khoản và sự thay đổi trong vận hành được lưu vết nhằm phục vụ cho mục đích quản trị, bảo mật và kiểm toán.
- Tích lũy kinh nghiệm thực tế trong việc đánh giá trạng thái hoạt động của ứng dụng, xử lý sự cố tại các nút thắt cổ chai tiềm ẩn và kiểm toán các hoạt động trong môi trường AWS.
- Hoàn thành toàn bộ các bài lab thực hành về Amazon CloudWatch và AWS CloudTrail nằm trong lộ trình học tập Cloud Journey.
- Củng cố nền tảng kỹ thuật vững chắc về khả năng quan sát (observability), kiểm toán và các giao thức bảo mật trên AWS, tạo bước đệm cho các kiến trúc và hoạt động vận hành đám mây nâng cao.

