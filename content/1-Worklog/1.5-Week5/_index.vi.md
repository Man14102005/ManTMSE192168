---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}
# Nhật ký công việc Tuần 5 (Week 5 Worklog)

### Mục tiêu tuần 5:
- Nắm vững các khái niệm nền tảng và kiến trúc của Amazon Relational Database Service (Amazon RDS).
- Khám phá các lợi ích vận hành khi sử dụng các giải pháp cơ sở dữ liệu được quản lý hoàn toàn (fully managed) trong hệ sinh thái AWS.
- Trải nghiệm thực hành khởi tạo, cấu hình và quản trị các Amazon RDS instance.
- Tìm hiểu cách tích hợp và thiết lập kết nối thành công giữa các ứng dụng và cơ sở dữ liệu quan hệ lưu trữ trên đám mây.

### Các công việc cần triển khai trong tuần này:

| Thứ | Nhiệm vụ thực hiện | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| **T2** | - Ôn tập các khái niệm Amazon S3 đã học ở tuần trước.<br>- Tìm hiểu kiến thức cơ bản về Amazon RDS và các trường hợp sử dụng phổ biến.<br>- So sánh Amazon RDS với các cơ sở dữ liệu tự quản lý truyền thống. | 12/10/2026 | 13/10/2026 | [AWS Study Group - Introduce](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| **T3** | - Nghiên cứu các database engine được hỗ trợ, bao gồm MySQL, PostgreSQL, MariaDB, SQL Server và Oracle.<br>- Tìm hiểu quy trình tạo một Amazon RDS instance. | 13/10/2026 | 13/10/2026 | [AWS Study Group - Prerequisite](https://aws.amazon.com/vi/rds/features/) |
| **T4** | - Khởi tạo một Amazon RDS instance.<br>- Cấu hình mạng, security groups và thông tin xác thực cơ sở dữ liệu.<br>- Thực hành kết nối với cơ sở dữ liệu bằng database client. | 13/10/2026 | 15/10/2026 | [AWS Study Group - Access RDS](https://aws.amazon.com/vi/rds/features/) |
| **T5** | - Tìm hiểu về sao lưu tự động (automated backups), snapshots và triển khai Multi-AZ.<br>- Khám phá cách giám sát cơ sở dữ liệu thông qua Amazon CloudWatch.<br>- Thực hành quản lý các bản sao lưu cơ sở dữ liệu. | 16/10/2026 | 17/10/2026 | [AWS Study Group - Modify RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html) |
| **T6** | - Rà soát lại quá trình triển khai RDS.<br>- Kiểm tra kết nối cơ sở dữ liệu và các tác vụ quản lý.<br>- Hoàn thành bài lab thực hành Tuần 5 và tổng kết kiến thức đã học. | 17/10/2026 | 18/10/2026 | [AWS Study Group - Cleanup](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-overview.html) |

### Kết quả đạt được tuần 5:
- Hiểu rõ mục đích cốt lõi của Amazon Relational Database Service (Amazon RDS) và nhận thức được các lợi ích vận hành khi tận dụng cơ sở dữ liệu được quản lý hoàn toàn trên AWS.
- Nắm vững các khái niệm kiến trúc RDS thiết yếu, bao gồm:
  - Database Instances (Phiên bản cơ sở dữ liệu)
  - Database Engines (Công cụ cơ sở dữ liệu)
  - Multi-AZ Deployments (Triển khai đa vùng sẵn sàng)
  - Automated Backups (Sao lưu tự động)
  - Manual Snapshots (Ảnh chụp nhanh thủ công)
- Khám phá hệ sinh thái đa dạng của các công cụ cơ sở dữ liệu được Amazon RDS hỗ trợ, cụ thể là MySQL, PostgreSQL, MariaDB, Microsoft SQL Server và Oracle Database.
- Khởi tạo thành công một Amazon RDS instance, cấu hình chuẩn xác các thông số mạng VPC và Security Group nền tảng.
- Thiết lập kết nối an toàn đến RDS instance bằng một database client tiêu chuẩn để xác thực trạng thái hoạt động và khả năng truy cập.
- Tích lũy kiến thức thực tế về việc thiết lập các chiến lược sao lưu tự động và tạo manual snapshots để đảm bảo khả năng khôi phục sau sự cố.
- Tìm hiểu cách theo dõi sức khỏe cơ sở dữ liệu, giám sát các chỉ số hiệu suất và duy trì sự ổn định vận hành thông qua Amazon CloudWatch.
- Hoàn thành toàn bộ các bài tập lab thực hành về RDS, chuyển hóa các khái niệm lý thuyết thành kỹ năng quản trị cơ sở dữ liệu thực tế trên đám mây.
- Củng cố nền tảng kỹ thuật vững chắc để tích hợp an toàn các cơ sở dữ liệu quan hệ với ứng dụng cloud-native, tạo bước đệm cho các thiết lập kiến trúc nâng cao trong những tuần tới.


