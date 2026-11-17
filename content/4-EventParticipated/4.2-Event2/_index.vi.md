---
title: "Event 2"
date: 2026-10-02
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---


# Bài thu hoạch “Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam”

### Mục Đích Của Sự Kiện

- Gặp gỡ, trao đổi với Dr. Werner Vogels, CTO của Amazon, trong buổi giao lưu dành cho cộng đồng
- Chia sẻ góc nhìn về cloud computing, AI và tương lai công nghệ tại Việt Nam
- Học từ kinh nghiệm hơn hai thập kỷ xây dựng hạ tầng quy mô toàn cầu tại Amazon và AWS
- Kết nối với sinh viên, kỹ sư và chuyên gia trong cộng đồng

### Danh Sách Diễn Giả

- **Dr. Werner Vogels** - Chief Technology Officer, Amazon
- **Cộng đồng AWS Study Group** - tổ chức và phát trực tiếp buổi chia sẻ

### Nội Dung Nổi Bật

#### Câu Chuyện Amazon: Từ Cơ Sở Dữ Liệu Quan Hệ Đến DynamoDB

- Khi Dr. Vogels gia nhập Amazon, không có phần mềm thương mại nào đáp ứng được quy mô vận hành của công ty
- Vào một ngày mua sắm cao điểm, cụm cơ sở dữ liệu quan hệ quá tải, lưu trữ dữ liệu khách hàng ngừng hoạt động trong một ngày
- Kiểm tra cho thấy khoảng **70% truy vấn là key-value đơn giản**, 20% dùng một bảng riêng lẻ, chỉ **10% cần đầy đủ tính năng quan hệ**
- Amazon xây dựng kho key-value phân tán của riêng mình, nền tảng cho **Dynamo và DynamoDB**
- **Bài học:** ở quy mô cực lớn, phần mềm có sẵn có thể thành rủi ro vận hành, và đôi khi cần tự xây công nghệ cho bài toán cốt lõi

#### Bài Học Về Operational Excellence

- **Đo ở P99.9:** độ trễ trung bình che giấu trải nghiệm tệ nhất, cần tối ưu phần đuôi
- **Giả định sẽ có lỗi:** thiết kế để hệ thống sống sót khi mất một hoặc hai data center
- **GameDay:** chủ động ngắt kết nối data center production để kiểm tra failover và khôi phục tự động
- **Pay-as-you-go:** không ràng buộc hợp đồng dài hạn, nhà cung cấp phải “kiếm” khách hàng mỗi ngày

#### Renaissance Developer: Năm Phẩm Chất

- **Tò mò và học liên tục:** công cụ thay đổi không ngừng
- **Tư duy hệ thống:** hiểu cách các dịch vụ tương tác ở quy mô lớn, không chỉ một module
- **Làm chủ (ownership):** kỹ sư vẫn chịu trách nhiệm về lỗi production, bảo mật và kiến trúc, kể cả khi AI viết code
- **Kiến thức hình chữ T:** chuyên sâu một lĩnh vực và hiểu rộng các lĩnh vực liền kề
- **Giao tiếp:** tìm ra vấn đề kinh doanh thật phía sau yêu cầu chạy theo trào lưu, và giải thích đánh đổi (ví dụ chi phí giữa uptime 99,99% và 99%)

#### Lời Khuyên Về AI Cho Developer Và Sinh Viên

- AI rút ngắn thời gian tạo prototype từ vài tuần xuống vài giờ
- AI giống một “trình biên dịch ngôn ngữ tự nhiên” không chính xác tuyệt đối, kết quả cần con người kiểm tra về bảo mật, trường hợp biên và hiệu năng
- AI giỏi các việc lặp lại, còn phán đoán, sáng tạo, sự đồng cảm và niềm tự hào nghề nghiệp vẫn là thế mạnh của con người

### Những Gì Học Được

#### Tư Duy Thiết Kế

- **Đo lường đúng chỉ số:** tối ưu trải nghiệm của người dùng tệ nhất, không chỉ mức trung bình
- **Thiết kế cho sự cố:** lỗi sẽ xảy ra, nên cần kiểm thử khả năng phục hồi thường xuyên
- **Chọn đúng công cụ cho đúng quy mô:** khi giải pháp có sẵn không đáp ứng, cần dám điều chỉnh hoặc xây mới

#### Kiến Trúc Kỹ Thuật

- Hiểu vì sao nhiều workload chỉ cần **key-value** thay vì cơ sở dữ liệu quan hệ đầy đủ, và đó là nguồn gốc của DynamoDB
- Nhận ra giá trị của **GameDay** và thiết kế đa data center để tăng độ sẵn sàng
- Hiểu đánh đổi giữa **chi phí và mức độ sẵn sàng** (99% so với 99,99%)

#### Phát Triển Bản Thân

- Hướng tới hình mẫu **Renaissance Developer**: học liên tục, tư duy hệ thống, làm chủ kết quả, hiểu rộng và giao tiếp tốt
- Dùng AI như công cụ tăng tốc nhưng **giữ con người trong vòng kiểm soát**

### Ứng Dụng Vào Công Việc

- **Dùng AI có kiểm soát:** luôn review code do AI tạo về bảo mật, trường hợp biên và hiệu năng
- **Theo dõi độ trễ ở P99/P99.9** trong các bài lab thay vì chỉ nhìn giá trị trung bình
- **Thử thiết kế chịu lỗi:** mô phỏng sự cố và kiểm tra khả năng tự phục hồi
- **Phân tích workload** trước khi chọn cơ sở dữ liệu, cân nhắc key-value như DynamoDB cho truy vấn đơn giản
- **Rèn kỹ năng giao tiếp:** giải thích đánh đổi kỹ thuật và chi phí cho người không chuyên

### Trải nghiệm trong event

Theo dõi buổi **Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam** là một trải nghiệm đáng nhớ, được lắng nghe một trong những nhà lãnh đạo có ảnh hưởng lớn nhất của ngành cloud. Một số trải nghiệm nổi bật:

#### Học hỏi từ một nhà lãnh đạo công nghệ

- Nghe câu chuyện thực tế về việc Amazon gặp sự cố ở quy mô lớn và từ đó xây DynamoDB
- Hiểu hơn tư duy xây dựng hệ thống: đo ở đuôi phân phối, giả định sẽ lỗi và luyện tập khôi phục

#### Trải nghiệm tư duy nghề nghiệp

- Khái niệm **Renaissance Developer** giúp tôi nhìn lại kỹ năng cần rèn luyện trong thời đại AI
- Thông điệp “AI viết code nhưng kỹ sư vẫn chịu trách nhiệm” khiến tôi quan tâm hơn tới việc hiểu và kiểm tra mã

#### Kết nối và trao đổi

- Buổi chia sẻ do cộng đồng AWS Study Group tổ chức, tạo cơ hội kết nối với các bạn cùng học Cloud và AI
- Mở rộng mạng lưới quan hệ trong cộng đồng tại TP.HCM

#### Bài học rút ra

- Ở quy mô lớn, vấn đề vận hành quan trọng không kém tính năng
- AI là công cụ tăng tốc, còn phán đoán và trách nhiệm vẫn thuộc về con người
- Học liên tục và tư duy hệ thống là nền tảng để giữ vững giá trị nghề nghiệp

#### Một số hình ảnh khi tham gia sự kiện
* Thêm các hình ảnh của các bạn tại đây
> Tổng thể, buổi giao lưu cho tôi những bài học cụ thể về xây dựng hệ thống đáng tin cậy và cách phát triển bản thân thành một kỹ sư có tư duy hệ thống trong thời đại AI.
