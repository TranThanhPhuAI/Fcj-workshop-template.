---
title: "Worklog Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 6:

* Tìm hiểu về AWS Lambda và mô hình Serverless trên AWS.
* Biết cách tạo và chạy Lambda Function bằng Python.
* Tìm hiểu Amazon API Gateway và cách kết nối với Lambda.
* Thực hành xây dựng API đơn giản và kiểm tra kết quả trả về.
* Tìm hiểu cách theo dõi và xử lý lỗi khi chạy Lambda.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2 | - Tìm hiểu AWS Lambda và cách hoạt động của Serverless.<br> - Tìm hiểu các thành phần cơ bản:<br>&emsp; + Lambda Function.<br>&emsp; + Runtime và Handler.<br>&emsp; + Execution Role.<br> - Tìm hiểu sự khác nhau giữa Lambda và EC2. | 19/10/2026 | 19/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | - Tìm hiểu cách tạo Lambda Function trên AWS.<br> - **Thực hành:**<br>&emsp; + Tạo Lambda Function bằng Python.<br>&emsp; + Viết code trả về dữ liệu JSON.<br>&emsp; + Tạo Test Event và chạy thử Function.<br>&emsp; + Kiểm tra kết quả sau khi chạy. | 20/10/2026 | 20/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 4 | - Tìm hiểu Amazon API Gateway và cách hoạt động.<br> - Tìm hiểu REST API, HTTP API và phương thức GET, POST.<br> - **Thực hành:**<br>&emsp; + Tạo HTTP API trên API Gateway.<br>&emsp; + Kết nối API Gateway với Lambda.<br>&emsp; + Tạo Route và kiểm tra API Endpoint. | 21/10/2026 | 21/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 5 | - Tiếp tục tìm hiểu cách xử lý request bằng Lambda.<br> - **Thực hành:**<br>&emsp; + Viết Lambda nhận dữ liệu từ API.<br>&emsp; + Gửi request GET và POST bằng Postman.<br>&emsp; + Kiểm tra dữ liệu JSON trả về.<br> - Tìm hiểu cách xử lý lỗi khi gọi API. | 22/10/2026 | 22/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 6 | - Tìm hiểu cách theo dõi hoạt động của Lambda.<br> - **Thực hành:**<br>&emsp; + Xem Logs trên Amazon CloudWatch.<br>&emsp; + Kiểm tra và chỉnh sửa Lambda Function.<br>&emsp; + Chạy thử lại API đã tạo.<br>&emsp; + Xóa các tài nguyên không còn sử dụng.<br> - Tổng hợp lại nội dung đã học trong tuần. | 23/10/2026 | 23/10/2026 | https://cloudjourney.awsstudygroup.com/ |



### Kết quả đạt được tuần 6:
* Hiểu được AWS Lambda là dịch vụ cho phép chạy code mà không cần trực tiếp quản lý máy chủ, phù hợp để xây dựng các ứng dụng Serverless.

* Nắm được các thành phần cơ bản của AWS Lambda:
  * Lambda Function: Chứa đoạn code được thực thi.
  * Runtime: Môi trường chạy code như Python hoặc Node.js.
  * Handler: Hàm xử lý khi Lambda được gọi.
  * Execution Role: Cấp quyền cho Lambda sử dụng các dịch vụ AWS.

* Biết cách tạo và cấu hình Lambda Function:
  * Tạo Function sử dụng Python.
  * Viết code xử lý và trả về dữ liệu JSON.
  * Tạo Test Event để kiểm tra Function.
  * Kiểm tra kết quả và trạng thái thực thi.

* Hiểu được Amazon API Gateway và cách sử dụng để xây dựng API:
  * Phân biệt REST API và HTTP API.
  * Hiểu cách hoạt động của phương thức GET và POST.
  * Biết cách tạo API và cấu hình Route.
  * Tìm hiểu cách API Gateway chuyển request đến Lambda.

* Thực hành kết nối API Gateway với Lambda:
  * Tạo HTTP API.
  * Kết nối API Gateway với Lambda Function.
  * Sử dụng API Endpoint để gửi request.
  * Nhận và kiểm tra dữ liệu JSON trả về.

* Biết cách sử dụng Postman để kiểm tra API:
  * Gửi request GET và POST.
  * Kiểm tra Status Code và Response Body.
  * Thử truyền dữ liệu vào API.
  * Tìm hiểu nguyên nhân một số lỗi khi API không trả về kết quả đúng.

* Tìm hiểu cách theo dõi và kiểm tra Lambda bằng Amazon CloudWatch:
  * Xem Logs khi Function được thực thi.
  * Kiểm tra thời gian thực thi của Lambda.
  * Xem thông báo lỗi để chỉnh sửa code.
  * Chạy thử lại Function sau khi sửa lỗi.

* Hiểu rõ hơn cách kết hợp các dịch vụ AWS để xây dựng ứng dụng:
  * API Gateway tiếp nhận request từ người dùng.
  * AWS Lambda thực hiện xử lý dữ liệu.
  * Kết quả được trả về thông qua API dưới dạng JSON.

* Biết cách kiểm tra và xóa tài nguyên không còn sử dụng sau khi hoàn thành bài lab để tránh phát sinh chi phí trên AWS.