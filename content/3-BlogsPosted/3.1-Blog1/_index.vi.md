---
title: "Blog 1"
date: 2026-11-27
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# TỰ ĐỘNG HÓA MÃ HÓA THUẬT NGỮ Y KHOA VỚI STEP FUNCTIONS VÀ AMAZON BEDROCK AGENTCORE

## Tổng quan (Overview) ##
Bài viết này minh họa cách nền tảng **Deltatre VESPER** tích hợp **AWS Elemental MediaTailor** với **Datazoom collector SDK** để đưa chuẩn đo lường mức độ hiển thị quảng cáo và lưu lượng truy cập không hợp lệ **IAB Open Measurement (OM SDK)** vào các luồng phát trực tuyến sử dụng **chèn quảng cáo phía máy chủ (SSAI)**. Giải pháp giúp nhà phát hành xác minh các tiêu chuẩn hiển thị **MRC** và **GroupM** cũng như nâng cao tỷ lệ **CPM** mà không cần tự xin chứng nhận **OM SDK** cho từng nền tảng hay để lộ tham số phiên nhạy cảm xuống thiết bị người dùng.

## Quá trình nghiên cứu (Research Process) ## 
- **Xác định bài toán miền ứng dụng:** Khảo sát điểm mù đo lường trong kiến trúc streaming **SSAI**, nơi việc ghép quảng cáo ở phía máy chủ khiến trình phát phía người dùng (client) không tải trực tiếp nội dung quảng cáo, gây khó khăn cho việc xác minh khả năng hiển thị, tỷ lệ xem hết và tính hợp lệ của lưu lượng.

- **Đánh giá tiêu chuẩn hiển thị & chứng nhận:** Phân tích các yêu cầu hiển thị của **MRC** (50% điểm ảnh hiển thị liên tục trong 2 giây) và **GroupM** (100% điểm ảnh hiển thị trong ít nhất một nửa thời lượng quảng cáo kèm bật âm thanh), cùng chi phí kỹ thuật và gia hạn hằng năm để duy trì chứng nhận **IAB OM SDK** trên từng nền tảng phát.

- **Định hình kiến trúc:** Xây dựng mô hình tích hợp hai URL tập trung cho **Deltatre VESPER**:
  - Sử dụng cơ chế khởi tạo phiên phía máy chủ với **AWS Elemental MediaTailor** (`playerParams`, `manifestParams` và `reportingMode: "client"`) để tách biệt luồng phát video (`manifestUrl`) với luồng theo dõi quảng cáo phía client (`trackingUrl`).
  - Ủy quyền vòng đời phiên **IAB OM SDK** và việc gửi tín hiệu (beacon) cho **Datazoom collector SDK**, đồng thời giữ token **CDN**, thông tin xác thực **ADS** và logic nhắm mục tiêu dưới sự kiểm soát của backend.

## Các chủ đề chính được đề cập (Main Topics Covered) ##
- **Luồng đo lường SSAI hai URL:** Tách biệt việc ghép manifest **HLS**/**DASH** (`manifestUrl`) khỏi quá trình client định kỳ gửi yêu cầu (poll) lấy metadata quảng cáo và kích hoạt beacon theo mốc phát (`trackingUrl`).

- **Khởi tạo phiên phía máy chủ (Server-Side Session Initialization):**
  - **Cấu hình Backend:** Truyền `playerParams`, `manifestParams` (ánh xạ sang `originParams` trong **Datazoom**) và `reportingMode: "client"` khi khởi tạo phiên tường minh.
  - **Thiết lập Client SDK:** Tạo phiên **MediaTailor** bằng `trackingUrl`, gắn vào ngữ cảnh **Datazoom** (`attachMediaTailorSession`), tùy chọn khởi chạy **OM SDK** (`startOmidSessionClient`) với quy tắc `accessModeHandler` theo từng nhà cung cấp xác minh, đồng thời phát video qua `manifestUrl`.

- **Vòng đời OM SDK & Xác minh tự động:** Đăng ký đối tác chứng nhận, khởi tạo `AdSession` (`owner=NATIVE`, `creative type=VIDEO`, `impression type=BEGIN_TO_RENDER`), ánh xạ giao diện và sự kiện phát, gửi trực tiếp tín hiệu đo lường tới **Integral Ad Science**, **DoubleVerify**, **Comscore**, cùng cơ chế phát hiện lưu lượng không hợp lệ **GIVT**/**SIVT**.

- **Vận hành quảng cáo tự phục vụ & hỗ trợ bởi AI:** Quản lý thẻ quảng cáo (ad-tag) theo khu vực và thiết bị (**web**, **di động** và **CTV**) thông qua macro động, kiểm tra cú pháp thời gian thực, công tắc tính năng (feature toggle) và tạo ad-tag bằng ngôn ngữ tự nhiên trên nền **Amazon Bedrock**.

## Kiến thức thu được (Knowledge Gained) ##
- **Khôi phục ngữ cảnh quảng cáo trong SSAI:** Hiểu sâu cách thức poll `trackingUrl` của **MediaTailor** kết nối quá trình ghép luồng phía máy chủ với việc theo dõi hiển thị và sự kiện ở phía client.

- **Tín hiệu hiển thị & chống gian lận phía Client:** Nắm vững cách **OM SDK** thu thập thông số khung nhìn (viewport), tỷ lệ điểm ảnh hiển thị, trạng thái foreground/background và mức âm lượng kết hợp kiểm tra **GIVT** và **SIVT** trên các thiết bị **iOS**, **Android**, web và **CTV**.

- **Bảo mật tập trung & Kiểm soát qua Feature Toggle:** Hiểu rõ cách khởi tạo phiên phía máy chủ giúp giữ token **CDN** và thông tin xác thực **ADS** tách biệt khỏi ứng dụng client, đồng thời cho phép bật/tắt tích hợp tập trung.

## Kỹ năng phát triển (Skills Developed) ##
- **Tích hợp MediaTailor & Datazoom:** Kết nối URL theo dõi phiên của **AWS Elemental MediaTailor** với ngữ cảnh **Datazoom collector SDK** và các hook khởi tạo **OM SDK** phía client.

- **Kiến trúc quảng cáo & đo lường đa nền tảng:** Thiết kế luồng phân phối và đo lường quảng cáo nhất quán trên **web**, **di động** và **CTV** mà không cần viết lại SDK tùy chỉnh cho từng ứng dụng client.

- **Tối ưu quy trình vận hành quảng cáo (Ad-Ops):** Ứng dụng kiểm tra macro tự phục vụ và tạo ad-tag hỗ trợ bởi **Amazon Bedrock** để giảm sai sót cấu hình trên danh mục nội dung đa khu vực.

## Bài học & Đánh giá (Reflection) ##
- Bài học giá trị nhất là **đo lường chuẩn hóa không đòi hỏi mọi nhà cung cấp dịch vụ streaming phải tự gánh chi phí chứng nhận độc lập** khi kết hợp khéo léo các SDK đã đạt chuẩn với lớp điều phối phía máy chủ.

- Giữ khâu khởi tạo phiên và các tham số nhạy cảm ở phía máy chủ—trong khi giao việc thu thập tín hiệu hiển thị thời gian thực cho client—mang lại cho nhà phát hành cả quyền kiểm soát vận hành lẫn sự tin cậy đạt chuẩn từ nhà quảng cáo.

## Hình ảnh
![Kiến trúc giải pháp quy trình mã hóa y tế](/ManTMSE192168/images/blog1.png)
<p align="center"><em>Hình 1: Kiến trúc nền tảng Deltatre VESPER.</em></p>

## Link ##
- AWS for M&E Blog: [Deltatre triển khai tiêu chuẩn IAB Open Measurement cùng với AWS Elemental MediaTailor và bộ công cụ phát triển phần mềm (SDK) phía khách hàng của Datazoom, giúp tăng cường khả năng đo lường quảng cáo đối với phương thức chèn quảng cáo phía máy chủ (server-side ad insertion).](https://aws.amazon.com/vi/blogs/media/deltatre-implements-iab-open-measurement-with-aws-elemental-mediatailor-and-datazoom-client-sdk-enhancing-ad-measurement-for-server-side-ad-insertion/)

