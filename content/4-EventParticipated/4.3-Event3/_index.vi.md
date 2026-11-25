---
title: "Event 3"
date: 2026-10-02
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch “Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam”

### Thông Tin Sự Kiện

- **Ngày:** Thứ Sáu, 02/10/2026
- **Thời gian:** 8:30 – 12:00
- **Địa điểm:** Bitexco Financial Tower, 2 Hải Triều, TP.HCM
- **Đơn vị tổ chức:** Cộng đồng AWS Study Group (phát trực tiếp trên YouTube)
- **Hình thức:** Giao lưu cộng đồng (fireside chat)

### Mục Đích Của Sự Kiện

- Gặp gỡ, lắng nghe Dr. Werner Vogels, CTO kiêm Phó Chủ tịch của Amazon, chia sẻ trong buổi giao lưu dành cho cộng đồng
- Tìm hiểu góc nhìn về hệ thống quy mô lớn, vận hành xuất sắc và vai trò của kỹ sư trong thời đại AI
- Học từ kinh nghiệm hơn hai thập kỷ xây dựng hạ tầng toàn cầu tại Amazon và AWS
- Kết nối với sinh viên, kỹ sư và chuyên gia trong cộng đồng

### Danh Sách Diễn Giả

- **Dr. Werner Vogels** - Chief Technology Officer và Vice President, Amazon
- **Cộng đồng AWS Study Group** - tổ chức và phát trực tiếp buổi chia sẻ

### Nội Dung Nổi Bật

#### Sự Cố Hàng Triệu Đô Và Khởi Nguồn Của DynamoDB

- Khi từ Đại học Cornell gia nhập Amazon hơn hai thập kỷ trước, Dr. Vogels nhận ra không có phần mềm thương mại nào đáp ứng được quy mô vận hành của Amazon
- Ngày 12/12, đúng ngày mua sắm cao điểm của mùa lễ, cụm cơ sở dữ liệu quan hệ (RAC) quá tải và kích hoạt một lỗi tiềm ẩn. Lưu trữ dữ liệu khách hàng ngừng hoạt động cả ngày, gây thiệt hại hàng triệu đô la
- Nhà cung cấp phần mềm chỉ ra Amazon đang dùng sản phẩm vượt xa giới hạn thiết kế, và Dr. Vogels nhận thấy họ nói đúng
- Khi phân tích cách dùng thực tế, các kỹ sư thấy:
  - **70% truy vấn là key-value đơn giản** (ví dụ lấy giỏ hàng theo ID)
  - **20% dùng một bảng riêng lẻ**, không liên kết
  - Chỉ **10% thật sự cần tính năng cơ sở dữ liệu quan hệ**
- Amazon tự thiết kế kho key-value phân tán, nền tảng của **Dynamo và DynamoDB**
- **Bài học:** ở quy mô cực lớn, phụ thuộc vào giải pháp có sẵn có thể thành rủi ro vận hành lớn, và lãnh đạo cần sẵn sàng tự xây công nghệ cho bài toán cốt lõi

#### Bốn Trụ Cột Của Operational Excellence

- **Đo ở phân vị 99.9 (P99.9):** chỉ nhìn độ trễ trung vị dễ gây hiểu lầm vì bỏ qua trải nghiệm tệ nhất của nhiều người dùng. Cần đo và tối ưu ở P99.9 để nâng toàn bộ đường hiệu năng
- **“Mọi thứ đều hỏng mọi lúc”:** kiến trúc được thiết kế để chịu được việc mất một hoặc hai data center mà dịch vụ không gián đoạn
- **GameDay:** các nhóm chủ động ngắt kết nối data center production trong diễn tập để kiểm tra failover tự động, loại bỏ can thiệp thủ công và tự động đồng bộ dữ liệu khi khôi phục
- **Đảo ngược mô hình kinh tế IT:** AWS tiên phong mô hình pay-as-you-go, giúp khách hàng không bị ràng buộc hợp đồng dài hạn trả trước. Nhà cung cấp phải làm tốt mỗi ngày để giữ khách hàng

#### Renaissance Developer: Năm Phẩm Chất

Trước lo ngại AI sẽ thay thế kỹ sư phần mềm, Dr. Vogels khẳng định lập trình viên vẫn giữ được giá trị nếu biết tiến hóa:

- **Tò mò và học liên tục:** ngôn ngữ và framework luôn thay đổi, kỹ sư giỏi coi học tập là cam kết suốt đời
- **Tư duy hệ thống:** nhìn bức tranh tổng thể và hiểu các microservice tương tác ra sao ở quy mô lớn, không chỉ một module riêng lẻ
- **Làm chủ (ownership):** AI có thể sinh code, nhưng trách nhiệm cuối cùng về lỗi production, lỗ hổng bảo mật và tính toàn vẹn kiến trúc thuộc về kỹ sư
- **Kiến thức hình chữ T:** ngoài chuyên sâu một lĩnh vực, cần hiểu rộng các mảng liền kề như UI, business logic và cơ sở dữ liệu để tối ưu luồng dữ liệu đầu cuối
- **Kỹ năng giao tiếp:** thường bị đánh giá thấp, nhưng giúp tìm ra vấn đề kinh doanh thật phía sau yêu cầu chạy theo trào lưu và giải thích rõ các đánh đổi (ví dụ chênh lệch chi phí giữa uptime 99,99% và 99%)

#### AI Là Chất Xúc Tác, Con Người Là Cốt Lõi

- AI rút ngắn chu kỳ tạo prototype từ vài tuần xuống vài giờ
- AI giống một trình biên dịch ngôn ngữ tự nhiên không chính xác tuyệt đối, kết quả vẫn cần con người đánh giá kỹ về rủi ro bảo mật, trường hợp biên và hiệu quả của code
- AI giỏi tự động hóa việc lặp lại, còn phán đoán, sáng tạo, sự đồng cảm và niềm tự hào nghề nghiệp là điều không thể thay thế
- Dr. Vogels kết thúc bằng lời của Đô đốc Grace Hopper, cảnh báo về sự tự mãn: “Cụm từ nguy hiểm nhất là: ‘Chúng ta vẫn luôn làm như vậy.’”

### Những Gì Học Được

#### Tư Duy Thiết Kế

- **Thiết kế từ cách dùng thực tế:** phân tích workload thật trước khi chọn công nghệ, như cách Amazon phát hiện 70% truy vấn chỉ là key-value
- **Đo lường đúng chỉ số:** tối ưu trải nghiệm của người dùng tệ nhất (P99.9), không chỉ mức trung bình
- **Thiết kế cho sự cố:** lỗi chắc chắn xảy ra, nên cần kiểm thử khả năng phục hồi thường xuyên

#### Kiến Trúc Kỹ Thuật

- Hiểu vì sao nhiều workload chỉ cần **key-value** thay vì cơ sở dữ liệu quan hệ đầy đủ, và đó là nguồn gốc của DynamoDB
- Nhận ra giá trị của **GameDay** và thiết kế chịu mất data center để tăng độ sẵn sàng
- Hiểu đánh đổi giữa **chi phí và mức độ sẵn sàng** (99% so với 99,99%)
- Khi giải pháp có sẵn không đáp ứng quy mô, cần dám điều chỉnh hoặc xây mới

#### Phát Triển Bản Thân

- Hướng tới hình mẫu **Renaissance Developer**: học liên tục, tư duy hệ thống, làm chủ kết quả, hiểu rộng và giao tiếp tốt
- Dùng AI như công cụ tăng tốc nhưng **giữ con người trong vòng kiểm soát**
- Tránh tư duy “vẫn luôn làm như vậy”, tập trung học liên tục thay vì sợ tự động hóa

### Ứng Dụng Vào Công Việc

- **Dùng AI có kiểm soát:** luôn review code do AI tạo về bảo mật, trường hợp biên và hiệu năng
- **Theo dõi độ trễ ở P99/P99.9** trong các bài lab thay vì chỉ nhìn giá trị trung bình
- **Thử thiết kế chịu lỗi:** mô phỏng sự cố và kiểm tra khả năng tự phục hồi
- **Phân tích workload** trước khi chọn cơ sở dữ liệu, cân nhắc key-value như DynamoDB cho truy vấn đơn giản
- **Rèn kỹ năng giao tiếp:** giải thích đánh đổi kỹ thuật và chi phí cho người không chuyên
- **Mở rộng kiến thức hình chữ T:** học thêm các mảng liền kề như UI, business logic và cơ sở dữ liệu

### Trải nghiệm trong event

Theo dõi buổi **Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam** là một trải nghiệm đáng nhớ, được lắng nghe một trong những nhà lãnh đạo có ảnh hưởng lớn nhất của ngành cloud. Một số trải nghiệm nổi bật:

#### Học hỏi từ một nhà lãnh đạo công nghệ

- Nghe câu chuyện thực tế về sự cố ngày mua sắm cao điểm và cách Amazon biến nó thành động lực xây dựng DynamoDB
- Hiểu hơn tư duy xây dựng hệ thống: đo ở đuôi phân phối, giả định sẽ lỗi và luyện tập khôi phục bằng GameDay

#### Trải nghiệm tư duy nghề nghiệp

- Khái niệm **Renaissance Developer** giúp tôi nhìn lại kỹ năng cần rèn luyện trong thời đại AI
- Thông điệp “AI viết code nhưng kỹ sư vẫn chịu trách nhiệm” khiến tôi quan tâm hơn tới việc hiểu và kiểm tra mã
- Lời trích của Grace Hopper nhắc tôi không tự mãn với cách làm cũ

#### Kết nối và trao đổi

- Buổi chia sẻ do cộng đồng AWS Study Group tổ chức, tạo cơ hội kết nối với các bạn cùng học Cloud và AI
- Mở rộng mạng lưới quan hệ trong cộng đồng tại TP.HCM

#### Bài học rút ra

- Ở quy mô lớn, vấn đề vận hành quan trọng không kém tính năng
- AI là chất xúc tác, còn phán đoán và trách nhiệm vẫn thuộc về con người
- Học liên tục và tư duy hệ thống là nền tảng để giữ vững giá trị nghề nghiệp

#### Một số hình ảnh khi tham gia sự kiện
![Fireside Chat with Dr. Werner](/images/4-EventParticipated/event.png)

![Fireside Chat with Dr. Werner](/images/4-EventParticipated/event2-10.png)

![Fireside Chat with Dr. Werner](/images/4-EventParticipated/2-10.png)

![Fireside Chat with Dr. Werner](/images/4-EventParticipated/2-10.1.png.jpg)
> Tổng thể, buổi giao lưu cho tôi những bài học cụ thể về xây dựng hệ thống đáng tin cậy và cách phát triển bản thân thành một kỹ sư có tư duy hệ thống trong thời đại AI.