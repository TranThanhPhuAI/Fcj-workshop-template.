---
title: "Worklog Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 7:

* Tìm hiểu Amazon DynamoDB và cách lưu trữ dữ liệu NoSQL trên AWS.
* Hiểu cách tạo và quản lý Table trong DynamoDB.
* Thực hành thêm, sửa, xóa và truy vấn dữ liệu.
* Tìm hiểu cách kết nối DynamoDB với AWS Lambda để xây dựng ứng dụng Serverless.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2 | - Tìm hiểu Amazon DynamoDB và cách hoạt động.<br> - Phân biệt cơ sở dữ liệu SQL và NoSQL.<br> - Tìm hiểu các thành phần cơ bản:<br>&emsp; + Table và Item.<br>&emsp; + Attribute.<br>&emsp; + Partition Key và Sort Key. | 26/10/2026 | 26/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | - Tìm hiểu cách tạo Table trên DynamoDB.<br> - Tìm hiểu các chế độ Read/Write Capacity.<br> - **Thực hành:**<br>&emsp; + Tạo Table trên DynamoDB.<br>&emsp; + Thiết lập Partition Key.<br>&emsp; + Thêm dữ liệu vào Table. | 27/10/2026 | 27/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 4 | - Tìm hiểu cách quản lý và truy vấn dữ liệu trên DynamoDB.<br> - **Thực hành:**<br>&emsp; + Thêm và cập nhật Item.<br>&emsp; + Sử dụng Query và Scan để lấy dữ liệu.<br>&emsp; + Xóa Item không cần sử dụng.<br> - Tìm hiểu sự khác nhau giữa Query và Scan. | 28/10/2026 | 28/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 5 | - Tìm hiểu cách kết nối DynamoDB với AWS Lambda.<br> - Tìm hiểu quyền IAM để Lambda truy cập DynamoDB.<br> - **Thực hành:**<br>&emsp; + Cấp quyền truy cập DynamoDB cho Lambda.<br>&emsp; + Sử dụng Python để đọc dữ liệu từ Table.<br>&emsp; + Kiểm tra dữ liệu trả về từ Lambda. | 29/10/2026 | 29/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 6 | - Tiếp tục thực hành sử dụng DynamoDB với Lambda.<br> - **Thực hành:**<br>&emsp; + Viết Lambda thêm và cập nhật dữ liệu.<br>&emsp; + Kiểm tra dữ liệu sau khi thực hiện.<br>&emsp; + Kiểm tra lỗi truy cập và phân quyền.<br>&emsp; + Xóa các tài nguyên không còn sử dụng.<br> - Tổng hợp lại kiến thức đã học trong tuần. | 30/10/2026 | 30/10/2026 | https://cloudjourney.awsstudygroup.com/ |


### Kết quả đạt được tuần 7:

* Hiểu được Amazon DynamoDB là dịch vụ cơ sở dữ liệu NoSQL trên AWS, giúp lưu trữ và truy xuất dữ liệu mà không cần tự quản lý máy chủ Database.

* Nắm được sự khác nhau giữa SQL và NoSQL:
  * SQL: Lưu trữ dữ liệu theo bảng với các hàng và cột, thường sử dụng ngôn ngữ SQL để truy vấn.
  * NoSQL: Có nhiều mô hình lưu trữ dữ liệu, phù hợp với những ứng dụng cần khả năng mở rộng linh hoạt.

* Hiểu được các thành phần cơ bản của DynamoDB:
  * Table: Nơi lưu trữ các dữ liệu.
  * Item: Một bản ghi dữ liệu trong Table.
  * Attribute: Các thông tin của một Item.
  * Partition Key: Khóa dùng để xác định và phân vùng dữ liệu.
  * Sort Key: Khóa bổ sung để sắp xếp và phân biệt Item trong cùng Partition Key.

* Biết cách tạo và quản lý Table trên DynamoDB:
  * Tạo Table và đặt tên.
  * Thiết lập Partition Key và Sort Key.
  * Thêm dữ liệu vào Table.
  * Kiểm tra thông tin và trạng thái của Table.

* Tìm hiểu các chế độ quản lý dung lượng đọc và ghi:
  * On-demand: Tự động điều chỉnh theo số lượng yêu cầu.
  * Provisioned: Cấu hình trước khả năng đọc và ghi dữ liệu.
  * Hiểu được ảnh hưởng của từng chế độ đến việc sử dụng tài nguyên và chi phí.

* Thực hành quản lý dữ liệu trong DynamoDB:
  * Thêm dữ liệu mới bằng PutItem.
  * Đọc dữ liệu bằng GetItem.
  * Cập nhật dữ liệu bằng UpdateItem.
  * Xóa dữ liệu bằng DeleteItem.
  * Tìm hiểu sự khác nhau giữa Query và Scan khi lấy dữ liệu.

* Tìm hiểu cách kết nối DynamoDB với AWS Lambda:
  * Cấu hình IAM Role để Lambda có quyền truy cập Table.
  * Sử dụng Python để đọc và ghi dữ liệu.
  * Kiểm tra dữ liệu trả về khi Lambda được thực thi.
  * Tìm hiểu cách xử lý lỗi khi không đủ quyền truy cập.

* Hiểu rõ hơn cách kết hợp các dịch vụ trong hệ thống Serverless:
  * API Gateway nhận yêu cầu từ người dùng.
  * Lambda xử lý các yêu cầu.
  * DynamoDB lưu trữ và quản lý dữ liệu.
  * Kết quả được trả về cho người dùng dưới dạng JSON.

* Biết cách kiểm tra và xóa những tài nguyên không còn sử dụng sau khi hoàn thành bài lab để hạn chế phát sinh chi phí.