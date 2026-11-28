---
title: "Các bài blogs đã đăng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

{{% notice warning %}}  
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}

Tại đây sẽ là phần liệt kê, giới thiệu các blogs mà các bạn đã đăng trên [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj). Ví dụ:

###  [Blog 1 - AUTOMATE MEDICAL CODING WITH STEP FUNCTIONSA AND AMAZON BEDROCK AGENTCORE](3.1-Blog1/)
Bài blog này trình bày cách tự động hóa quy trình mã hóa thuật ngữ y khoa lâm sàng bằng cách kết hợp điều phối luồng xử lý xác định qua **AWS Step Functions** với khả năng suy luận AI có giới hạn từ **Amazon Bedrock AgentCore**. Giải pháp triển khai một quy trình tối ưu chi phí và đặt an toàn lên hàng đầu: ưu tiên tra cứu chính xác cùng danh sách chặn an toàn, chỉ chuyển tiếp những thuật ngữ lâm sàng mơ hồ đến AI agent để đánh giá ngữ nghĩa, đồng thời đảm bảo mọi quyết định định tuyến cuối cùng đều có thể kiểm toán và chịu sự giám sát của con người.

###  [Blog 2 - LEVEL UP YOUR AI-POWERED GAME BACKEND WITH AMAZON DYNAMODB](3.2-Blog2/)
Bài blog này trình bày cách xây dựng backend game tích hợp AI bằng cách tận dụng các tính năng mới của **Amazon DynamoDB**, giải quyết bài toán sống còn về lưu trữ trạng thái bền vững và nhất quán trên quy mô toàn cầu cho các trải nghiệm game tạo sinh. Bằng cách kết hợp Tính nhất quán mạnh đa vùng (**Multi-Region Strong Consistency - MRSC**) cho các giao dịch quan trọng, tích hợp **Zero-ETL** với **Amazon SageMaker Lakehouse** để huấn luyện lại mô hình theo thời gian thực, lưu vết trạng thái agent qua thư viện **LangGraph DynamoDBSaver**, cùng chính sách giảm 50% chi phí throughput on-demand, các studio game có thể dễ dàng vận hành các NPC tạo sinh có trí nhớ dài hạn và AI Dungeon Master liên tục mà không cần tự xây dựng hạ tầng phức tạp.

###  [Blog 3 - HOW UTS ESTABLISHED A MODERN CURRICULUM DATA SERVICES FOUNDATION ON AWS](3.3-Blog3/)
Bài blog này trình bày cách các tổ chức có thể giải quyết bài toán quá tải cảnh báo bảo mật và thiếu hụt nhân lực vận hành bằng cách kết hợp các dịch vụ giám sát native của **AWS** với nền tảng **Aurora Agentic SOC của Arctic Wolf**, được cung cấp trực tiếp qua **AWS Marketplace**. Bằng việc triển khai pipeline thu thập dữ liệu hướng sự kiện hoàn toàn serverless (**kết hợp AWS Security Hub, Amazon EventBridge, Amazon Data Firehose, AWS Lambda và Amazon S3**), dữ liệu cảnh báo được chuyển giao theo thời gian thực tới mô hình **AI agent "Swarm of Experts" và đội ngũ chuyên gia Concierge Security 24/7 của Arctic Wolf, giúp chuyển hóa các tín hiệu cảnh báo thô thành các quyết định xử lý nhanh chóng, chính xác theo ngữ cảnh và tự động khắc phục sự cố.