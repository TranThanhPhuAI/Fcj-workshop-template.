---
---
title: "Worklog Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 3:

* Tham gia sự kiện AWS Cloud & AI Day Hanoi Watch Party tại TP.HCM để tìm hiểu thêm về công nghệ Cloud và AI.
* Tìm hiểu Amazon VPC và cách xây dựng mạng riêng trên AWS.
* Hiểu cách hoạt động của Subnet, Internet Gateway và Route Table.
* Thực hành cấu hình mạng VPC và kiểm tra kết nối với EC2.
* Tìm hiểu cách bảo mật mạng bằng Security Group và Network ACL.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2 | - Tham gia sự kiện AWS Cloud & AI Day Hanoi Watch Party tại TP.HCM.<br> - Theo dõi các phần chia sẻ về Cloud và AI trên AWS.<br> - Tìm hiểu thêm về những ứng dụng thực tế của AWS. | 28/09/2026 | 28/09/2026 | |
| 3 | - Tìm hiểu Amazon VPC và các thành phần cơ bản:<br>&emsp; + CIDR Block.<br>&emsp; + Public Subnet và Private Subnet.<br> - **Thực hành:**<br>&emsp; + Tạo VPC trên AWS.<br>&emsp; + Tạo các Subnet cho VPC. | 29/09/2026 | 29/09/2026 | https://cloudjourney.awsstudygroup.com/ |
| 4 | - Tìm hiểu Internet Gateway và Route Table.<br> - Tìm hiểu cách kết nối VPC với Internet.<br> - **Thực hành:**<br>&emsp; + Tạo Internet Gateway và gắn vào VPC.<br>&emsp; + Tạo Route Table và cấu hình đường đi cho Public Subnet. | 30/09/2026 | 30/09/2026 | https://cloudjourney.awsstudygroup.com/ |
| 5 | - Tìm hiểu Security Group và Network ACL.<br> - Phân biệt Inbound Rules và Outbound Rules.<br> - **Thực hành:**<br>&emsp; + Cấu hình Security Group cho EC2 trong VPC.<br>&emsp; + Kiểm tra kết nối SSH đến EC2.<br>&emsp; + Tìm hiểu cách cấu hình Network ACL. | 01/10/2026 | 01/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 6 | - Tìm hiểu thêm về Private Subnet và NAT Gateway.<br> - **Thực hành:**<br>&emsp; + Kiểm tra lại VPC, Subnet và Route Table.<br>&emsp; + Kiểm tra kết nối mạng của EC2.<br>&emsp; + Xem sơ đồ mạng bằng VPC Resource Map.<br> - Tổng hợp lại các nội dung đã học và xóa tài nguyên không sử dụng. | 02/10/2026 | 02/10/2026 | https://cloudjourney.awsstudygroup.com/ |



### Kết quả đạt được tuần 3:

* Tham gia sự kiện AWS Cloud & AI Day Hanoi Watch Party tại TP.HCM:
  * Có cơ hội tìm hiểu thêm về các công nghệ Cloud và AI trên AWS.
  * Biết thêm một số hướng ứng dụng AWS trong thực tế.

* Hiểu được Amazon VPC là dịch vụ cho phép tạo và quản lý mạng riêng trên AWS.

* Nắm được các thành phần cơ bản của VPC:
  * CIDR Block: Xác định dải địa chỉ IP cho mạng.
  * Public Subnet: Subnet có thể định tuyến trực tiếp ra Internet qua Internet Gateway.
  * Private Subnet: Subnet không có đường định tuyến trực tiếp ra Internet Gateway.
  * Internet Gateway: Cho phép các tài nguyên được cấu hình phù hợp kết nối với Internet.
  * Route Table: Quản lý đường đi của lưu lượng mạng.

* Tìm hiểu và thực hành cấu hình VPC:
  * Tạo VPC với CIDR Block.
  * Tạo Public Subnet và Private Subnet.
  * Tạo và gắn Internet Gateway vào VPC.
  * Cấu hình Route Table cho Public Subnet.

* Hiểu thêm về cách quản lý kết nối mạng của EC2:
  * Cấu hình Security Group cho EC2.
  * Kiểm tra kết nối SSH.
  * Kiểm tra địa chỉ IP và kết nối Internet của EC2.

* Tìm hiểu về bảo mật mạng trên AWS:
  * Security Group: Kiểm soát lưu lượng truy cập của tài nguyên.
  * Network ACL: Kiểm soát lưu lượng ở cấp Subnet.
  * Phân biệt cách hoạt động của Security Group và Network ACL.

* Tìm hiểu cách hoạt động của NAT Gateway, giúp các tài nguyên trong Private Subnet truy cập ra ngoài mà không cần nhận kết nối trực tiếp từ Internet.

* Biết cách sử dụng VPC Resource Map để xem các thành phần mạng và kiểm tra lại cấu hình VPC.

* Hiểu rõ hơn cách kết hợp VPC, Subnet và EC2 để xây dựng môi trường mạng trên