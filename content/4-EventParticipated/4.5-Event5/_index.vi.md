---
title: "Event 5"
date: 2026-12-12
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Bài thu hoạch “FCAJ CloudOps Workshop”

### Thông Tin Sự Kiện

- **Ngày:** Thứ Bảy, 12/12/2026
- **Thời gian:** 9:00 – 12:00
- **Địa điểm:** Tầng 26, Bitexco Financial Tower, 2 Hải Triều, TP.HCM
- **Đơn vị tổ chức:** Cộng đồng First Cloud AI Journey (FCAJ), phối hợp Cloud Mastery FPT
- **Hình thức:** Trực tiếp, có workshop và trò chơi tương tác

### Mục Đích Của Sự Kiện

- Giới thiệu cách làm CloudOps hiện đại trên AWS, vượt ra ngoài cách vận hành truyền thống
- Hiểu cách thiết kế hệ thống chịu lỗi: khi mất cả một Availability Zone thì kiến trúc có sống sót không
- Nắm cách kết nối mạng giữa nhiều VPC bằng VPC Peering và Transit Gateway
- Học quy trình đưa code từ khâu bảo mật đến phát hành an toàn trong doanh nghiệp
- Kết nối với cộng đồng FCAJ và các kỹ sư đang làm thực tế

### Danh Sách Diễn Giả

- **Phuc Khang** – FCAJ x Cloud Mastery FPT
- **Nguyen Van Duy Khiem** – DevSecOps Engineer, STYL Solutions
- **Le Tan Luc** – Cloud Native Engineer, LPC Corporation

### Nội Dung Nổi Bật

#### Build, Break, Heal: Beyond Traditional CloudOps on AWS

- Cách tiếp cận CloudOps theo ba bước: **xây dựng** hệ thống, **chủ động làm hỏng** nó để kiểm tra, rồi **tự phục hồi**
- Trò chơi tương tác: mỗi vòng là một kiến trúc chạy trên 2 AZ, sự cố xảy ra thường là mất toàn bộ AZ-a, người chơi có 3 giây để chọn kiến trúc sống hay sập (giơ tay trái là SỐNG, tay phải là SẬP)
- Lưu ý khi chơi: phải đọc kỹ đề vì không phải vòng nào cũng giống nhau

#### VPC Peering & Transit Gateway: Connecting the Sky

- Cách kết nối nhiều VPC với nhau trên AWS
- So sánh VPC Peering (kết nối trực tiếp từng cặp) và Transit Gateway (trung tâm kết nối nhiều VPC)
- Chia sẻ góc nhìn thực tế từ kỹ sư DevSecOps và Cloud Native

#### Workshop CloudOps: From secure code to safe release

- Chủ đề: **CloudOps: Enterprise in Action**, cách doanh nghiệp vận hành thực tế
- Đi qua chuỗi từ code an toàn đến phát hành an toàn, gắn với các mảng bảo mật và quản trị (security, governance)

### Những Gì Học Được

#### Tư Duy Thiết Kế

- **Thiết kế để chịu lỗi:** coi sự cố là chuyện chắc chắn sẽ xảy ra, không phải ngoại lệ
- **Một AZ là chưa đủ:** kiến trúc chạy trên 2 AZ trở lên mới sống sót khi mất AZ-a
- **Kiểm tra bằng cách phá thử:** tự gây lỗi có kiểm soát giúp phát hiện điểm yếu trước khi người dùng gặp
- **Bảo mật đi cùng phát hành:** an toàn phải nằm trong quy trình từ lúc viết code

#### Kiến Trúc Kỹ Thuật

- **Multi-AZ:** phân bổ tài nguyên qua nhiều AZ để một AZ lỗi không làm sập cả hệ thống
- **VPC Peering:** đơn giản, kết nối trực tiếp hai VPC, phù hợp khi số lượng VPC ít
- **Transit Gateway:** gom kết nối nhiều VPC về một điểm, dễ mở rộng và quản lý hơn khi hệ thống lớn
- **Quy trình phát hành an toàn:** kết hợp kiểm tra bảo mật, quản trị và tự động hóa trước khi đưa lên production

#### Phát Triển Bản Thân

- Thấy rõ CloudOps là khối kiến thức đáng đầu tư nếu muốn theo hướng Cloud và DevOps
- Học cách đọc kỹ yêu cầu và quyết định nhanh dưới áp lực qua trò chơi chọn phe

### Ứng Dụng Vào Công Việc

- **Rà soát kiến trúc:** kiểm tra dự án của mình đã chạy trên ít nhất 2 AZ chưa
- **Thử mô phỏng sự cố:** tắt thử một tài nguyên trong lab để xem hệ thống phục hồi thế nào
- **Thực hành mạng:** dựng lab hai VPC với Peering rồi thử lại bằng Transit Gateway để so sánh
- **Chuẩn hóa quy trình:** thêm bước kiểm tra bảo mật vào pipeline CI/CD
- **Duy trì kết nối:** tiếp tục tham gia cộng đồng FCAJ để học hỏi từ các anh chị đi trước

### Trải nghiệm trong event

Tham gia sự kiện lần này là một buổi sáng bổ ích, vừa có kiến thức kỹ thuật vừa có phần chơi tương tác nên không bị khô khan. Một số trải nghiệm nổi bật:

#### Học hỏi từ các chuyên gia

- Nghe các kỹ sư đang làm thực tế chia sẻ về CloudOps, mạng và phát hành an toàn
- Hiểu hơn cách một hệ thống được thiết kế để chịu lỗi

#### Trò chơi tương tác

- Phần chơi “mất AZ-a” khiến việc học về Multi-AZ trở nên dễ nhớ và vui hơn
- Phải quyết định trong 3 giây nên buộc bản thân nắm chắc kiến thức nền

#### Kết nối và trao đổi

- Gặp gỡ các bạn cùng học Cloud và AI trong cộng đồng FCAJ tại TP.HCM
- Mở rộng mạng lưới quan hệ với mentor và các anh chị đi trước

#### Bài học rút ra

- Hệ thống tốt là hệ thống vẫn chạy khi có sự cố
- Chọn đúng cách kết nối mạng giúp hệ thống dễ mở rộng
- Bảo mật cần được đưa vào quy trình ngay từ đầu, không đợi đến cuối

#### Một số hình ảnh khi tham gia sự kiện
![FCAJ CloudOps Workshop](/images/4-EventParticipated/12-12.1.jpg)

![FCAJ CloudOps Workshop](/images/4-EventParticipated/12-12.2.jpg)

![FCAJ CloudOps Workshop](/images/4-EventParticipated/12-12.3.jpg)

![FCAJ CloudOps Workshop](/images/4-EventParticipated/12-12.4.jpg)

![FCAJ CloudOps Workshop](/images/4-EventParticipated/12-12.5.jpg)

![FCAJ CloudOps Workshop](/images/4-EventParticipated/12-12.6.jpg)

![FCAJ CloudOps Workshop](/images/4-EventParticipated/12-12.7.jpg)

![FCAJ CloudOps Workshop](/images/4-EventParticipated/12-12.8.jpg)

> Tổng thể, buổi workshop giúp tôi hiểu rõ hơn cách thiết kế, kết nối và phát hành hệ thống trên AWS một cách an toàn, đồng thời có thêm kết nối trong cộng đồng.
