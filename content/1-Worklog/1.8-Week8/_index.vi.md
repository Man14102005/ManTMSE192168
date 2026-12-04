---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}
# Nhật ký công việc Tuần 8 (Week 8 Worklog)

### Mục tiêu tuần 8:

- Tìm hiểu các nguyên lý cơ bản về đóng gói ứng dụng (containerization) và Docker.
- Hiểu rõ mục đích của Amazon Elastic Container Registry (Amazon ECR) và Amazon Elastic Container Service (Amazon ECS).
- Thực hành xây dựng, lưu trữ và triển khai các ứng dụng dạng container trên AWS.
- Hiểu được những lợi ích của việc sử dụng container trong triển khai ứng dụng trên nền tảng đám mây.

### Các công việc cần triển khai trong tuần này:

| Ngày | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| **T2** | - Xem lại các khái niệm về bảng điều khiển (dashboard), cảnh báo (alarm) của CloudWatch và nhật ký (log) của CloudTrail đã học trong tuần trước..<br>- Tìm hiểu cơ bản về containerization và Docker.<br>- Nghiên cứu sự khác biệt giữa máy ảo (virtual machines) và containers. | 02/11/2026 | 03/11/2026 | [AWS Study Group - Introduce](https://aws.amazon.com/what-is/serverless-computing/) |
| **T3** | - Cài đặt Docker và tìm hiểu các lệnh Docker cơ bản.<br>- Tạo Docker Images sử dụng Dockerfiles.<br>- Thực hành build (xây dựng) và chạy các containers trên máy cục bộ. | 03/11/2026 | 04/11/2026 | [AWS Study Group - Install Docker](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-docker.html) |
| **T4** | - Tìm hiểu về Amazon Elastic Container Registry (Amazon ECR).<br>- Tạo một kho lưu trữ container riêng (private container repository).<br>- Đẩy (Push) Docker Images từ máy cục bộ lên Amazon ECR. | 05/11/2026 | 05/11/2026 | [AWS Study Group - Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html) |
| **T5** | - Tìm hiểu về Amazon Elastic Container Service (Amazon ECS).<br>- Tạo ECS Cluster, Task Definition và Service.<br>- Triển khai một ứng dụng được container hóa sử dụng Amazon ECS. | 06/11/2026 | 06/11/2026 | [AWS Study Group - Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html) |
| **T6** | - Xác minh việc triển khai của ứng dụng container hóa.<br>- Giám sát trạng thái container và khắc phục các sự cố triển khai. | 07/11/2026 | 08/11/2026 | 

### Kết quả đạt được tuần 8:

- Hiểu rõ khái niệm container hóa (containerization) cùng những ưu điểm của nó so với phương pháp triển khai bằng máy ảo (virtual machine) truyền thống.
- Nắm vững các thành phần cơ bản của Docker, bao gồm:
  * Docker Images
  * Docker Containers
  * Dockerfiles
  * Docker Hub
- Xây dựng thành công các Docker Image và chạy các ứng dụng dạng container trong môi trường cục bộ (local environment).
- Biết cách tạo và quản lý các kho lưu trữ container (container repository) riêng tư bằng dịch vụ Amazon Elastic Container Registry (Amazon ECR).
- Đưa (push) thành công các Docker Image lên Amazon ECR để lưu trữ và quản lý trên nền tảng đám mây.
- Hiểu rõ kiến ​​trúc và quy trình làm việc của Amazon Elastic Container Service (Amazon ECS), bao gồm:
  * ECS Cluster
  * Task Definition
  * Service
- Triển khai thành công ứng dụng dạng container trên Amazon ECS và xác minh rằng dịch vụ đang hoạt động chính xác.
- Tích lũy kinh nghiệm thực tế trong việc giám sát các ứng dụng dạng container và xử lý các vấn đề thường gặp khi triển khai.
- Hoàn thành tất cả các bài thực hành (hands-on labs) liên quan đến Docker, Amazon ECR và Amazon ECS trong lộ trình học tập "Cloud Journey".
- Xây dựng nền tảng vững chắc để triển khai các ứng dụng dạng container có khả năng mở rộng, đồng thời chuẩn bị cho việc phát triển các ứng dụng hiện đại theo mô hình cloud-native (tối ưu cho đám mây).

