---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


# Nhật ký công việc Tuần 2 (Week 2 Worklog)

### Mục tiêu Tuần 2:
- Nắm vững các khái niệm cơ bản về Amazon Virtual Private Cloud (VPC).
- Tìm hiểu cách thức hoạt động của mạng trong môi trường AWS.
- Tạo và cấu hình một Custom VPC.
- Thực hành triển khai các tài nguyên AWS bên trong VPC.

### Kế hoạch công việc trong tuần:

| Thứ | Nhiệm vụ thực hiện | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| **T2** | - Ôn tập các khái niệm IAM đã học từ Tuần 2.<br>- Tìm hiểu các khái niệm cơ bản về Amazon VPC và mạng đám mây.<br>- Hiểu về dải phân bổ IP (CIDR blocks), địa chỉ IPv4 và kiến trúc VPC. | 21/09/2026 | 22/09/2026 |  |
| **T3** | - Tạo một Custom VPC.<br>- Cấu hình Public Subnet và Private Subnet.<br>- Tìm hiểu cách các bảng định tuyến (Route Tables) hoạt động bên trong VPC. | 22/09/2026 | 22/09/2026 | [AWS Study Group - Create VPC](https://docs.aws.amazon.com/vpc/latest/userguide/create-vpc.html) |
| **T4** | - Tạo và cấu hình Internet Gateway.<br>- Liên kết (Associate) Route Tables với các Subnet tương ứng.<br>- Kiểm tra kết nối Internet từ Public Subnet. | 22/09/2026 | 23/09/2026 | [AWS Study Group - Create Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/working-with-igw.html) |
| **T5** | - Khởi tạo một EC2 instance nằm bên trong Custom VPC.<br>- Cấu hình Security Groups và Network ACLs.<br>- Kiểm thử kết nối SSH vào EC2 instance. | 23/09/2026 | 25/09/2026 | [AWS Study Group - Launch Instance](https://blog.devgenius.io/launching-an-ec2-in-custom-vpc-2f55d721b89) |
| **T6** | - Rà soát lại kiến trúc VPC đã tạo trong tuần.<br>- Xử lý sự cố mạng (troubleshoot) nếu có.<br>- Hoàn thành bài lab thực hành và tổng kết các kiến thức đã học. | 26/09/2026 | 27/09/2026 | [AWS Study Group - Cleanup](https://builder.aws.com/content/3KhQ6DsRL02nfBb3GpHnaa7jTiY/building-my-first-aws-network-a-hands-on-vpc-lab) |

### Kết quả đạt được trong Tuần 2:
- **Nắm vững nền tảng VPC:** Hiểu rõ mục đích cốt lõi của Amazon Virtual Private Cloud (VPC) trong việc xây dựng các môi trường mạng đám mây an toàn và cô lập.
- **Hiểu các thành phần mạng cốt lõi:** Làm quen với các thành phần thiết yếu của VPC, cụ thể là Subnets, Route Tables, Internet Gateways, Security Groups và Network ACLs.
- **Thực hành triển khai mạng (Provisioning):** Tự tay xây dựng thành công một Custom VPC từ đầu, thiết lập cả Public và Private Subnet.
- **Kích hoạt kết nối Internet:** Cấu hình Internet Gateways và Route Tables để định tuyến thành công lưu lượng bên ngoài vào các tài nguyên nằm trong Public Subnet.
- **Triển khai và kiểm thử tài nguyên:** Khởi tạo một EC2 instance bên trong Custom VPC và xác thực kết nối mạng thông qua SSH.
- **Triển khai an ninh mạng:** Phân biệt rõ sự khác nhau trong cách thức hoạt động giữa Security Groups và Network ACLs, cũng như cách chúng bổ trợ cho nhau để bảo vệ các tài nguyên trên AWS.
- **Hiểu về sự tích hợp các thành phần:** Nắm được cách các thành phần mạng khác nhau tương tác để cho phép giao tiếp an toàn, hiệu quả giữa các dịch vụ AWS.
- **Hoàn thiện kiến trúc mạng thực tế:** Hoàn thành toàn bộ các bài tập thực hành về VPC, xây dựng sự tự tin trong việc thiết kế và triển khai các kiến trúc mạng nền tảng trên AWS.


