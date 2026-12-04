---
title: "Blog 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.3. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}

# TỰ ĐỘNG HÓA QUÁ TRÌNH TẠO ẢNH HỆ THỐNG TÙY CHỈNH VỚI EC2 IMAGE BUILDER DÀNH CHO AMAZON WORKSPACES

## Tổng quan ##
Bài viết hướng dẫn cách sử dụng **EC2 Image Builder** để tự động hóa hoàn toàn quy trình tạo, kiểm thử và phân phối các bản sao hệ điều hành chuẩn (golden image) cho hệ sinh thái **Amazon WorkSpaces**. Thay vì thực hiện các bước thủ công tốn thời gian và dễ phát sinh sai lệch cấu hình sau mỗi chu kỳ cập nhật bản vá, quản trị viên có thể định nghĩa trạng thái mong muốn dưới dạng đường ống tự động (pipeline) nhằm xuất ra các **Amazon Machine Image (AMI)** đồng nhất, sẵn sàng tích hợp vào cả bốn mô hình triển khai của **Amazon WorkSpaces**.

## Quy trình nghiên cứu ##
- **Phân tích hạn chế của quy trình thủ công:** Đánh giá ba nút thắt cốt lõi khi quản trị viên tự xây dựng golden image theo chu kỳ (tốn hàng giờ thao tác thủ công của kỹ sư cấp cao, phát sinh sai lệch cấu hình giữa các phiên bản và không thể mở rộng quy mô khi phải duy trì nhiều biến thể cho từng phòng ban hoặc khu vực).
- **Khảo sát kiến trúc tự động hóa:** Nghiên cứu cơ chế vận hành khép kín của **EC2 Image Builder**—từ việc khởi tạo máy ảo tạm thời, chạy tuần tự các thành phần cài đặt phần mềm, kiểm thử xác thực cho đến đóng gói AMI và tự động dọn dẹp tài nguyên.
- **Đối chiếu mô hình tích hợp đa dịch vụ:** Phân tích cách một bản AMI duy nhất sau khi kiểm thử có thể phân phối đồng thời tới bốn dịch vụ thuộc nhóm máy tính ảo của AWS tùy theo nhu cầu cấp phép và quản lý hạ tầng của doanh nghiệp.

## Các chủ đề chính được đề cập ##
- **Ba thách thức của quản lý golden image thủ công:** Chỉ ra sự tương đồng giữa việc tự cài đặt image thủ công với việc vận hành hạ tầng thiếu công cụ quản lý bằng mã nguồn (Infrastructure-as-Code), dẫn đến việc cùng một quy trình đầu vào nhưng không đảm bảo đầu ra giống hệt nhau.
- **Đường ống tự động hóa với EC2 Image Builder:** Giải thích cấu trúc của một pipeline bao gồm image nguồn, các thành phần xây dựng, các thành phần kiểm thử và thiết lập phân phối. Quy trình có thể kích hoạt theo lịch định kỳ (ví dụ thứ Hai tuần thứ ba hàng tháng theo lịch cập nhật bản vá) và tự động dừng lại kèm thông báo nếu phát hiện lỗi ở bước kiểm thử.
- **Bốn đích đến trong hệ sinh thái Amazon WorkSpaces:**
  - **WorkSpaces Personal** với mô hình mang theo giấy phép riêng (BYOL): Phục vụ doanh nghiệp đã có sẵn bản quyền Microsoft Windows Desktop muốn triển khai máy tính ảo cố định, chuyên biệt và đồng nhất ngay từ ngày đầu.
  - **WorkSpaces Applications**: Hỗ trợ cả hệ điều hành Windows Desktop lẫn Server để truyền phát (streaming) từng ứng dụng đóng gói riêng lẻ hoặc toàn bộ môi trường desktop.
  - **WorkSpaces Core Bundles** (BYOL): Mô hình quản lý qua API tinh gọn dành cho các tổ chức sử dụng hệ sinh thái kết nối và phần mềm khách của bên thứ ba.
  - **WorkSpaces Core Managed Instances**: Mở rộng mô hình điều khiển bằng API trực tiếp lên hạ tầng **Amazon EC2** trong tài khoản và mạng riêng ảo (**Amazon VPC**) của khách hàng.
- **Bốn lợi ích vận hành đo lường được:** Đảm bảo tính nhất quán mặc định, rút ngắn thời gian đưa vào sử dụng từ hàng giờ xuống còn vài phút, nâng cao khả năng kiểm toán thông qua nhật ký xây dựng và lịch sử phiên bản, đồng thời dễ dàng mở rộng thêm biến thể mới chỉ bằng cách thêm cấu hình pipeline.

## Kiến thức thu được ##
- **Áp dụng tư duy Infrastructure-as-Code cho vòng đời image:** Việc đóng gói quy trình cài đặt, bảo mật và kiểm thử phần mềm thành một pipeline có quản lý phiên bản giúp loại bỏ hoàn toàn tình trạng trôi dạt cấu hình và lỗi thao tác của con người.
- **Tái sử dụng một nguồn image chuẩn cho nhiều kiến trúc triển khai:** Một AMI đầu ra duy nhất từ **EC2 Image Builder** có thể đáp ứng đồng thời cả nhu cầu máy tính ảo cố định, truyền phát ứng dụng lẫn hạ tầng tự quản lý kết nối qua API mà không cần duy trì nhiều quy trình riêng lẻ.
- **Tự động hóa quản lý tài nguyên tạm thời:** Dịch vụ tự động khởi tạo và hủy bỏ máy ảo trung gian sau khi đóng gói xong, giúp đội ngũ kỹ thuật không cần túc trực giám sát và tránh phát sinh chi phí tài nguyên dư thừa.

## Kỹ năng phát triển ##
- **Thiết kế đường ống tự động hóa image:** Nắm vững cách tổ chức các giai đoạn trong **EC2 Image Builder** từ chọn nguồn, cài đặt thành phần, viết kịch bản kiểm thử xác thực cho đến cấu hình đích phân phối.
- **Lựa chọn kiến trúc dịch vụ máy tính ảo:** Phân biệt rõ yêu cầu kỹ thuật và mô hình bản quyền giữa **WorkSpaces Personal**, **WorkSpaces Applications** và **WorkSpaces Core** để định tuyến bản dựng phù hợp.
- **Chuẩn hóa quy trình tuân thủ & kiểm toán:** Biết cách tận dụng báo cáo kiểm thử và lịch sử phiên bản thành phần của pipeline làm bằng chứng tuân thủ bảo mật thay cho tài liệu ghi chép thủ công.

## Chiêm nghiệm & Đánh giá ##
- Việc duy trì golden image thủ công thường âm thầm tiêu tốn lượng lớn thời gian của các kỹ sư giàu kinh nghiệm vào những thao tác lặp đi lặp lại mỗi tháng, làm chậm tiến độ cải tiến bảo mật và tối ưu trải nghiệm người dùng.
- Kết hợp **EC2 Image Builder** với **Amazon WorkSpaces** biến quá trình cập nhật bản vá định kỳ thành một dây chuyền tự động có thể kiểm chứng và lặp lại chính xác, tạo nền tảng vững chắc cho các tổ chức vận hành môi trường làm việc từ xa ở quy mô lớn.
- 
## Hình ảnh
![Blog 3](/ManTMSE192168/images/BLOG-3.jpg)
<p align="center"><em>Hình 1: Quy trình xử lý hình ảnh tự động của EC2 Image Builder</em></p>

## Link
- Truyền phát ứng dụng và máy tính để bàn: [Tự động hóa quá trình tạo ảnh hệ thống tùy chỉnh với EC2 Image Builder dành cho Amazon WorkSpaces](https://aws.amazon.com/vi/blogs/desktop-and-application-streaming/automate-custom-image-builds-with-ec2-image-builder-for-amazon-workspaces/)

