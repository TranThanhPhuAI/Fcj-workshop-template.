---
title: "Worklog Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 8:

* Tìm hiểu Amazon CloudWatch và cách giám sát tài nguyên trên AWS.
* Hiểu cách sử dụng CloudWatch Metrics và Logs để theo dõi hoạt động của hệ thống.
* Thực hành tạo CloudWatch Alarm để cảnh báo khi hệ thống gặp vấn đề.
* Tìm hiểu cách tạo Dashboard để theo dõi các thông số của hệ thống.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2 | - Tìm hiểu Amazon CloudWatch và cách hoạt động.<br> - Tìm hiểu các thành phần cơ bản:<br>&emsp; + CloudWatch Metrics.<br>&emsp; + CloudWatch Logs.<br>&emsp; + CloudWatch Alarms.<br> - Tìm hiểu cách sử dụng CloudWatch để giám sát tài nguyên AWS. | 02/11/2026 | 02/11/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | - Tìm hiểu cách theo dõi Metrics trên CloudWatch.<br> - **Thực hành:**<br>&emsp; + Xem CPU Utilization của EC2.<br>&emsp; + Kiểm tra Network In và Network Out.<br>&emsp; + Xem biểu đồ và các thông số hoạt động của EC2. | 03/11/2026 | 03/11/2026 | https://cloudjourney.awsstudygroup.com/ |
| 4 | - Tìm hiểu CloudWatch Logs và Logs Insights.<br> - **Thực hành:**<br>&emsp; + Xem Log Groups và Log Streams.<br>&emsp; + Sử dụng Logs Insights để tìm kiếm Logs.<br>&emsp; + Lọc các Logs có chứa ERROR và WARN.<br> - Tìm hiểu cách sử dụng Logs để kiểm tra lỗi hệ thống. | 04/11/2026 | 04/11/2026 | https://cloudjourney.awsstudygroup.com/ |
| 5 | - Tìm hiểu CloudWatch Alarms và Amazon SNS.<br> - **Thực hành:**<br>&emsp; + Tạo CloudWatch Alarm cho CPU của EC2.<br>&emsp; + Thiết lập ngưỡng cảnh báo.<br>&emsp; + Cấu hình SNS để gửi thông báo qua Email.<br>&emsp; + Kiểm tra trạng thái của Alarm. | 05/11/2026 | 05/11/2026 | https://cloudjourney.awsstudygroup.com/ |
| 6 | - Tìm hiểu cách tạo CloudWatch Dashboard.<br> - **Thực hành:**<br>&emsp; + Tạo Dashboard để theo dõi hệ thống.<br>&emsp; + Thêm biểu đồ CPU và Network vào Dashboard.<br>&emsp; + Kiểm tra Metrics và các cảnh báo đã tạo.<br> - Tổng hợp nội dung đã học và dọn dẹp tài nguyên không sử dụng. | 06/11/2026 | 06/11/2026 | https://cloudjourney.awsstudygroup.com/ |


### Kết quả đạt được tuần 8:

* Hiểu được Amazon CloudWatch là dịch vụ giúp theo dõi hoạt động và hiệu suất của các tài nguyên trên AWS.

* Nắm được các thành phần cơ bản của CloudWatch:
  * Metrics: Các thông số dùng để theo dõi hiệu suất hệ thống.
  * Logs: Lưu trữ thông tin và các sự kiện xảy ra trong quá trình hoạt động.
  * Alarms: Thiết lập cảnh báo khi một thông số vượt ngưỡng.
  * Dashboard: Hiển thị các thông số và biểu đồ trên cùng một giao diện.

* Biết cách sử dụng CloudWatch Metrics để giám sát EC2:
  * CPU Utilization: Theo dõi mức sử dụng CPU.
  * Network In: Theo dõi dữ liệu mạng nhận vào.
  * Network Out: Theo dõi dữ liệu mạng gửi đi.
  * Xem biểu đồ để kiểm tra hoạt động của EC2 theo thời gian.

* Tìm hiểu và thực hành sử dụng CloudWatch Logs:
  * Xem các Log Groups và Log Streams.
  * Sử dụng Logs Insights để tìm kiếm thông tin.
  * Lọc các Logs có chứa ERROR hoặc WARN.
  * Hiểu cách sử dụng Logs để tìm nguyên nhân khi ứng dụng gặp lỗi.

* Biết cách tạo và cấu hình CloudWatch Alarms:
  * Chọn Metric cần theo dõi.
  * Thiết lập ngưỡng cảnh báo cho CPU.
  * Cấu hình thời gian và điều kiện kích hoạt Alarm.
  * Kiểm tra các trạng thái OK, ALARM và INSUFFICIENT_DATA.

* Tìm hiểu cách sử dụng Amazon SNS để nhận thông báo:
  * Tạo SNS Topic.
  * Thêm Email nhận thông báo.
  * Xác nhận đăng ký nhận thông báo qua Email.
  * Kết nối SNS với CloudWatch Alarm.

* Thực hành tạo CloudWatch Dashboard:
  * Tạo Dashboard mới.
  * Thêm các biểu đồ CPU và Network.
  * Sắp xếp các biểu đồ để dễ theo dõi.
  * Kiểm tra các thông số hoạt động của hệ thống trên cùng một giao diện.

* Hiểu rõ hơn cách sử dụng CloudWatch để theo dõi và phát hiện các vấn đề trong hệ thống AWS:
  * Phát hiện khi CPU sử dụng quá cao.
  * Theo dõi tình trạng hoạt động của các tài nguyên.
  * Kiểm tra Logs khi có lỗi xảy ra.
  * Nhận thông báo khi hệ thống vượt ngưỡng đã thiết lập.

* Biết cách kiểm tra và xóa các Alarm, Dashboard và tài nguyên không còn sử dụng sau khi hoàn thành bài lab để tránh phát sinh chi phí.