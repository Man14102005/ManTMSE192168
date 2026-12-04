---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}
# Nhật ký công việc Tuần 6 (Week 6 Worklog)

### Mục tiêu tuần 6:
- Tìm hiểu các nguyên lý cơ bản về Elastic Load Balancing (ELB) trên AWS.
- Hiểu vai trò của Amazon EC2 Auto Scaling trong việc cải thiện tính khả dụng và khả năng mở rộng của ứng dụng.
- Thực hành triển khai Application Load Balancer và Auto Scaling Group.
- Tìm hiểu cách xây dựng kiến ​​trúc ứng dụng có tính khả dụng cao và khả năng mở rộng linh hoạt trên AWS.

### Các công việc cần triển khai trong tuần này:

| Ngày | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| **T2** | - Ôn tập các khái niệm Amazon RDS đã học ở tuần trước.<br>- Tìm hiểu cơ bản về Elastic Load Balancing (ELB) và các loại load balancers khác nhau hiện có trên AWS. | 19/10/2026 | 19/10/2026 | [AWS Study Group - Introduce](https://aws.amazon.com/vi/rds/features/) |
| **T3** | - Nghiên cứu cách hoạt động của Application Load Balancer (ALB).<br>- Thực hành tạo Target Group và cấu hình Health Checks cho các EC2 instances. | 19/10/2026 | 20/10/2026 | [AWS Study Group - Prerequisite](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| **T4** | - Triển khai Application Load Balancer.<br>- Đăng ký nhiều EC2 instances vào Target Group.<br>- Kiểm tra việc phân bổ lưu lượng truy cập qua các EC2 instances. | 20/10/2026 | 22/10/2026 | [AWS Study Group - Create ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-application-load-balancer.html) |
| **T5** | - Tìm hiểu về Amazon EC2 Auto Scaling.<br>- Tạo Launch Template và Auto Scaling Group.<br>- Cấu hình các chính sách mở rộng (scaling policies) dựa trên mức sử dụng CPU. | 23/10/2026 | 24/10/2026 | [AWS Study Group - Create ASG](https://docs.aws.amazon.com/autoscaling/ec2/userguide/get-started-with-ec2-auto-scaling.html) |
| **T6** | - Xác minh hoạt động của Load Balancer và Auto Scaling Group.<br>- Mô phỏng lưu lượng truy cập ứng dụng để quan sát các sự kiện Scale Out và Scale In.<br>- Ôn tập các chủ đề trong tuần và hoàn thành bài thực hành. | 24/10/2026 | 25/10/2026 | [AWS Study Group - Cleanup](https://docs.aws.amazon.com/autoscaling/ec2/userguide/tutorial-ec2-auto-scaling-load-balancer.html) |


### Kết quả đạt được tuần 6:
* Nắm vững chức năng cốt lõi của Elastic Load Balancing (ELB) trong việc định tuyến lưu lượng mạng đến một cách hiệu quả trên nhiều instance EC2.
* Làm quen với các thành phần chính của ELB, bao gồm:
  * Application Load Balancer (ALB)
  * Target Group (Nhóm đích)
  * Listener (Bộ lắng nghe)
  * Health Check (Kiểm tra trạng thái hoạt động)
* Triển khai thành công một Application Load Balancer và liên kết Target Group với nhiều instance EC2 bên dưới.
* Hiểu rõ cơ chế của Health Check và cách theo dõi trạng thái hoạt động của các instance EC2 được quản lý bởi Load Balancer.
* Nắm vững những kiến ​​thức cơ bản về Amazon EC2 Auto Scaling, hiểu rõ vai trò quan trọng của dịch vụ này trong việc tự động điều chỉnh năng lực tính toán để đáp ứng nhu cầu ứng dụng luôn thay đổi.
* Thiết lập và cấu hình thành công các thành phần mở rộng quy mô (scaling) thiết yếu:
  * Launch Template (Mẫu khởi chạy)
  * Auto Scaling Group (Nhóm tự động mở rộng quy mô)
  * Scaling Policy (Chính sách mở rộng quy mô)
* Theo dõi các hoạt động mở rộng quy mô (Scale Out) và thu hẹp quy mô (Scale In) thông qua việc mô phỏng lưu lượng truy cập, từ đó hiểu sâu hơn về cách AWS đảm bảo hiệu suất ứng dụng ổn định và tính sẵn sàng cao.
* Hoàn thành tất cả các bài thực hành về Elastic Load Balancing và Auto Scaling trong chương trình đào tạo "Cloud Journey".
* Xây dựng nền tảng vững chắc để thiết kế các môi trường đám mây trên AWS với khả năng sẵn sàng cao, khả năng mở rộng linh hoạt và khả năng chống chịu lỗi (fault-tolerant).

