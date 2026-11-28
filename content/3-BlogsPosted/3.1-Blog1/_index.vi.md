---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}

# TỰ ĐỘNG HÓA MÃ HÓA THUẬT NGỮ Y KHOA VỚI STEP FUNCTIONS VÀ AMAZON BEDROCK AGENTCORE

## Tổng quan (Overview) ##
Bài blog này trình bày cách tự động hóa quy trình mã hóa thuật ngữ y khoa lâm sàng bằng cách kết hợp điều phối luồng xử lý xác định qua **AWS Step Functions** với khả năng suy luận AI có giới hạn từ **Amazon Bedrock AgentCore**. Giải pháp triển khai một quy trình tối ưu chi phí và đặt an toàn lên hàng đầu: ưu tiên tra cứu chính xác cùng danh sách chặn an toàn, chỉ chuyển tiếp những thuật ngữ lâm sàng mơ hồ đến **AI Agent** để đánh giá ngữ nghĩa, đồng thời đảm bảo mọi quyết định định tuyến cuối cùng đều có thể kiểm toán và chịu sự giám sát của con người.

## Quá trình nghiên cứu (Research Process) ##
* **Xác định bài toán miền (Domain Problem Identification):** Nghiên cứu các thách thức cốt lõi trong xử lý dữ liệu thử nghiệm lâm sàng, nơi việc chuyển đổi các mô tả triệu chứng dạng chữ tự do (free-text verbatims) sang các từ điển y khoa tiêu chuẩn (**MedDRA**/**WHODrug**) mang tính sống còn đối với độ an toàn, nhưng lại bị đè nặng bởi các bước đánh giá thủ công, lặp đi lặp lại.

* **Đánh giá rủi ro & tính khả thi của AI (AI Risk & Feasibility Assessment):** Đánh giá rủi ro khi sử dụng các mô hình ngôn ngữ lớn (**LLM**) không ràng buộc, nhận diện các cạm bẫy như đường dẫn thực thi không xác định (non-deterministic), chi phí token cao và khó khăn trong việc tạo vết kiểm toán (**audit trails**) có thể tái hiện để phục vụ tuân thủ quy chuẩn.

* **Định hình giải pháp kiến trúc (Architectural Framing):** Xây dựng nguyên tắc kiến trúc **"rẻ nhất trước, xác định trước"** (cheapest-first, deterministic-first):
  * Thực thi nguyên tắc tách biệt mối quan tâm (**separation of concerns**), trong đó **Step Functions** nắm giữ trình tự và các cổng phê duyệt (approval gates), trong khi **AI Agent** hoạt động nghiêm ngặt trong một bước có giới hạn duy nhất.
  * Tận dụng **Amazon Aurora PostgreSQL Serverless v2** với **pgvector** để hợp nhất dữ liệu từ điển tham chiếu quan hệ và vector nhúng ngữ nghĩa (embeddings) vào một nơi lưu trữ duy nhất.

## Các chủ đề chính (Main Topics Covered) ##
* **Điều phối xác định vs. Suy luận có giới hạn (Deterministic Orchestration vs. Bounded Reasoning):** Thiết lập ranh giới rõ ràng giữa một máy trạng thái (**state machine**) có thể dự đoán được và khả năng suy luận xác suất của LLM.

* **Quy trình phân tầng leo thang (Tiered Escalation Pipeline):**
  * **Danh sách chặn an toàn (Safety Block-list):** Chặn ngay lập tức các thuật ngữ quá rộng hoặc tiềm ẩn nguy hiểm (ví dụ: *"HAEMORRHAGE"*) mà không cần gọi mô hình.
  * **Khớp chính xác & Từ đồng nghĩa (Exact & Synonym Matching):** Tra cứu cơ sở dữ liệu chi phí thấp cho các trường hợp rõ ràng.
  * **Khớp ngữ nghĩa bằng Agent (Agentic Semantic Matching):** Chỉ gọi **Bedrock AgentCore** đối với các trường hợp không tìm thấy hoặc thuật ngữ mơ hồ.

* **Tích hợp Amazon Bedrock AgentCore:** Sử dụng cơ chế tích hợp **invokeHarness** tối ưu hóa, khai báo system prompt rõ ràng và sử dụng các công cụ theo giao thức ngữ cảnh mô hình (**MCP**) thông qua **AgentCore Gateway**.

* **Vết kiểm toán & Nguồn gốc dữ liệu (Audit Trails & Lineage):** Lưu trữ toàn bộ đường dẫn phân cấp y tế và lý do giải thích cho quyết định, hỗ trợ việc tuân thủ quy định và thẩm định lâm sàng.

## Kiến thức tiếp thu được (Knowledge Gained) ##
* **Mô hình thiết kế Bounded AI (Bounded AI Design Patterns):** Hiểu sâu hơn về cách thiết lập ranh giới kiểm soát các mô hình tạo sinh, đảm bảo chúng chỉ đưa ra đánh giá cục bộ mà không tự ý quyết định luồng vận hành toàn cục của hệ thống.

* **Kiến trúc AI Serverless (Serverless AI Architectures):** Nắm vững cách tích hợp **AWS Step Functions**, **AWS Lambda**, **Bedrock AgentCore** và **Aurora Serverless v2** cho các khối lượng công việc thực tế trong môi trường production.

* **Nguyên tắc tuân thủ y tế (Healthcare Compliance Principles):** Học cách đáp ứng các tiêu chuẩn khắt khe (như **HIPAA** và **GxP**) thông qua lịch sử thực thi bất biến và các cơ chế xử lý dự phòng xác định.

## Kỹ năng phát triển (Skills Developed) ##
* **Kỹ thuật xây dựng State Machine (State Machine Engineering):** Thiết kế quy trình **AWS Step Functions** có khả năng chịu lỗi, hỗ trợ kiểm toán, định tuyến dựa trên ngưỡng điểm tin cậy và cấu hình chiến lược thử lại (retry).

* **Quản trị Agent & Gọi công cụ (Agent Harnessing & Tool Calling):** Định nghĩa các ràng buộc công cụ (tool contracts) chặt chẽ, cấu trúc câu truy vấn tìm kiếm ngữ nghĩa và tích hợp qua giao thức **MCP**.

* **Tối ưu hóa chi phí Cloud (Cloud Cost Optimization):** Triển khai cơ chế lọc dữ liệu phân tầng nhằm chặn các tác vụ lặp lại trước khi chúng chạm tới các endpoint mô hình nền tảng đắt đỏ.

## Chiêm nghiệm & Đánh giá (Reflection) ##
* Bài học đắt giá nhất là **AI tạo sinh mang lại giá trị cao nhất khi nó không phải là tầng thực thi mặc định**. AI nên được dành riêng cho các tình huống cần đánh giá ngữ cảnh và giải quyết sự mơ hồ ngữ nghĩa, thay vì dùng cho các tác vụ so khớp dữ liệu có thể đoán trước.

* Việc áp đặt cơ chế quản trị ra bên ngoài mô hình—bằng cách giữ logic định tuyến hoàn toàn trong bộ điều phối (**orchestrator**)—chính là bản thiết kế chuẩn mực để đưa AI vào các ngành công nghiệp đòi hỏi độ chính xác và tính tuân thủ cao một cách an toàn.

## Hình ảnh
![Kiến trúc giải pháp quy trình mã hóa y tế](/ManTMSE192168/images/L1.png)
<p align="center"><em>Hình 1: Kiến trúc giải pháp quy trình mã hóa y tế.</em></p>

<br>

![Quy trình ra quyết định mã hóa y tế với ba kết quả cuối cùng, thể hiện bằng ký hiệu hoạt động UML](/images/L1.1.png)
<p align="center"><em>Hình 2: Quy trình ra quyết định mã hóa y tế với ba kết quả cuối cùng, được thể hiện theo ký hiệu hoạt động UML.</em></p>

## Link ##
- AWS Architecture Blog: [Tự động hóa mã hóa y tế với Step Functions và Amazon Bedrock AgentCore](https://aws.amazon.com/vi/blogs/architecture/automate-medical-coding-with-step-functions-and-amazon-bedrock-agentcore/)

- Bài đăng Facebook trên AWS Study Group VN: [Tự động hóa mã hóa y tế với Step Functions và Amazon Bedrock AgentCore](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2328653041232988/?rdid=aHJ2Y7kir5Vzkshe#)
