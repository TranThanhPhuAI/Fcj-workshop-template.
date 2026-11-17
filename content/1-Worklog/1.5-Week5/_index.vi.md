---
title: "Worklog Tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 5:

* Tìm hiểu Amazon RDS và cách lưu trữ dữ liệu trên AWS.
* Hiểu cách tạo và quản lý cơ sở dữ liệu MySQL trên RDS.
* Thực hành kết nối, truy vấn và sao lưu dữ liệu trên RDS.
* Tìm hiểu cách bảo mật và theo dõi hoạt động của Database.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2 | - Tìm hiểu Amazon RDS và cách hoạt động.<br> - Tìm hiểu các Database Engine:<br>&emsp; + MySQL.<br>&emsp; + PostgreSQL.<br>&emsp; + MariaDB.<br> - Tìm hiểu DB Instance và cách quản lý Database trên RDS. | 12/10/2026 | 12/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | - Tìm hiểu cách tạo RDS Database trên AWS.<br> - Tìm hiểu DB Subnet Group và Security Group cho RDS.<br> - **Thực hành:**<br>&emsp; + Tạo RDS MySQL.<br>&emsp; + Cấu hình thông tin Database.<br>&emsp; + Kiểm tra trạng thái RDS sau khi tạo. | 13/10/2026 | 13/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 4 | - Tìm hiểu cách kết nối với RDS MySQL.<br> - Tìm hiểu Endpoint và Port của Database.<br> - **Thực hành:**<br>&emsp; + Kết nối từ EC2 đến RDS.<br>&emsp; + Tạo Database và Table.<br>&emsp; + Thực hiện các câu lệnh SQL để thêm và xem dữ liệu. | 14/10/2026 | 14/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 5 | - Tìm hiểu cách sao lưu dữ liệu trên RDS.<br>&emsp; + Automated Backup.<br>&emsp; + Manual Snapshot.<br> - **Thực hành:**<br>&emsp; + Tạo Snapshot cho Database.<br>&emsp; + Kiểm tra các bản sao lưu.<br> - Tìm hiểu cách khôi phục dữ liệu từ Snapshot. | 15/10/2026 | 15/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 6 | - Tìm hiểu cách quản lý và theo dõi RDS.<br> - **Thực hành:**<br>&emsp; + Kiểm tra Metrics trên CloudWatch.<br>&emsp; + Xem Logs và trạng thái Database.<br>&emsp; + Kiểm tra lại kết nối và truy vấn MySQL.<br>&emsp; + Xóa các tài nguyên không còn sử dụng.<br> - Tổng hợp lại nội dung đã học trong tuần. | 16/10/2026 | 16/10/2026 | https://cloudjourney.awsstudygroup.com/ |

### Kết quả đạt được tuần 5:


* Hiểu được Amazon RDS là dịch vụ quản lý cơ sở dữ liệu quan hệ trên AWS, giúp giảm bớt công việc cài đặt và quản lý Database thủ công.

* Nắm được một số Database Engine phổ biến trên RDS:
  * MySQL: Cơ sở dữ liệu quan hệ thường dùng trong các ứng dụng web.
  * PostgreSQL: Hệ quản trị cơ sở dữ liệu có nhiều tính năng nâng cao.
  * MariaDB: Hệ quản trị cơ sở dữ liệu tương thích với MySQL.

* Biết cách tạo và cấu hình RDS MySQL:
  * Tạo DB Instance và lựa chọn cấu hình phù hợp.
  * Sử dụng DB Subnet Group để xác định mạng cho Database.
  * Cấu hình Security Group để cho phép kết nối đến RDS.
  * Kiểm tra trạng thái Database sau khi tạo.

* Thực hành kết nối và sử dụng RDS MySQL:
  * Kết nối từ EC2 đến RDS thông qua Endpoint và Port.
  * Tạo Database và Table để lưu trữ dữ liệu.
  * Sử dụng các câu lệnh SQL cơ bản như CREATE, INSERT, SELECT.
  * Kiểm tra dữ liệu sau khi thêm vào Database.

* Tìm hiểu cách sao lưu và khôi phục dữ liệu trên RDS:
  * Automated Backup: Tự động sao lưu dữ liệu theo cấu hình.
  * Manual Snapshot: Tạo bản sao lưu thủ công khi cần thiết.
  * Biết cách sử dụng Snapshot để khôi phục Database.

* Biết cách theo dõi hoạt động của Database:
  * Kiểm tra trạng thái DB Instance trên AWS Console.
  * Theo dõi CPU, dung lượng lưu trữ và số lượng kết nối.
  * Xem Logs để tìm hiểu nguyên nhân khi Database gặp lỗi.
  * Kiểm tra khả năng kết nối và truy vấn dữ liệu.

* Hiểu rõ hơn cách kết hợp các dịch vụ AWS:
  * EC2 dùng để chạy ứng dụng và kết nối đến Database.
  * RDS dùng để lưu trữ và quản lý dữ liệu.
  * VPC và Security Group giúp kiểm soát kết nối giữa các tài nguyên.

* Biết cách kiểm tra và xóa các tài nguyên không còn sử dụng sau khi hoàn thành bài lab để hạn chế phát sinh chi phí trên AWS.