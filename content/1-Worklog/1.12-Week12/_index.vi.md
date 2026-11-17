---
title: "Worklog Tuần 12"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}

### Mục tiêu tuần 12:

* Xây dựng một ứng dụng quản lý công việc đơn giản trên AWS.
* Áp dụng các kiến thức đã học để triển khai ứng dụng thực tế.
* Tìm hiểu cách kết hợp các dịch vụ AWS trong một hệ thống.
* Kiểm tra, hoàn thiện ứng dụng và tổng kết quá trình học tập.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2 | - Lên ý tưởng cho Mini Project quản lý công việc.<br> - Xác định các chức năng chính:<br>&emsp; + Thêm và xem công việc.<br>&emsp; + Cập nhật trạng thái công việc.<br>&emsp; + Xóa công việc.<br> - Vẽ sơ đồ kiến trúc và lựa chọn các dịch vụ AWS phù hợp. | 30/11/2026 | 30/11/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | - Bắt đầu xây dựng ứng dụng bằng Python.<br> - Tìm hiểu cách kết nối ứng dụng với DynamoDB.<br> - **Thực hành:**<br>&emsp; + Tạo API quản lý công việc.<br>&emsp; + Tạo Table lưu thông tin công việc.<br>&emsp; + Kiểm tra chức năng thêm, sửa và xóa dữ liệu. | 01/12/2026 | 01/12/2026 | https://cloudjourney.awsstudygroup.com/ |
| 4 | - Tìm hiểu cách đóng gói ứng dụng để triển khai lên AWS.<br> - **Thực hành:**<br>&emsp; + Viết Dockerfile cho ứng dụng.<br>&emsp; + Build Docker Image.<br>&emsp; + Chạy thử Container trên máy tính.<br>&emsp; + Push Image lên Amazon ECR. | 02/12/2026 | 02/12/2026 | https://cloudjourney.awsstudygroup.com/ |
| 5 | - Tiếp tục triển khai ứng dụng lên AWS.<br> - **Thực hành:**<br>&emsp; + Tạo ECS Service sử dụng Fargate.<br>&emsp; + Cấu hình kết nối với DynamoDB.<br>&emsp; + Kiểm tra ứng dụng sau khi triển khai.<br> - Tìm hiểu và sửa một số lỗi gặp phải khi chạy ứng dụng. | 03/12/2026 | 03/12/2026 | https://cloudjourney.awsstudygroup.com/ |
| 6 | - Kiểm tra lại các chức năng của ứng dụng.<br> - **Thực hành:**<br>&emsp; + Kiểm tra quá trình cập nhật ứng dụng qua CI/CD.<br>&emsp; + Xem Logs trên CloudWatch.<br>&emsp; + Kiểm tra dữ liệu trên DynamoDB.<br> - Tổng hợp kết quả thực hành và hoàn thiện báo cáo.<br> - Dọn dẹp các tài nguyên AWS không còn sử dụng. | 04/12/2026 | 04/12/2026 | https://cloudjourney.awsstudygroup.com/ |



### Kết quả đạt được tuần 12:

* Hiểu được quy trình xây dựng và triển khai một ứng dụng đơn giản trên nền tảng AWS, từ bước lên ý tưởng đến khi đưa ứng dụng vào hoạt động.

* Biết cách lên kế hoạch và thiết kế một Mini Project:
  * Xác định các chức năng cần có trong ứng dụng.
  * Lựa chọn công nghệ và dịch vụ AWS phù hợp.
  * Vẽ sơ đồ kiến trúc để mô tả các thành phần của hệ thống.
  * Phân chia công việc thành các bước để dễ thực hiện.

* Thực hành xây dựng ứng dụng quản lý công việc bằng Python:
  * Tạo API để thêm và xem danh sách công việc.
  * Xây dựng chức năng cập nhật và xóa công việc.
  * Kiểm tra dữ liệu đầu vào và kết quả trả về.
  * Tìm hiểu cách xử lý một số lỗi khi gọi API.

* Biết cách sử dụng Amazon DynamoDB để lưu trữ dữ liệu cho ứng dụng:
  * Tạo Table để lưu thông tin công việc.
  * Thiết lập khóa chính cho dữ liệu.
  * Kết nối ứng dụng Python với DynamoDB.
  * Thực hiện thêm, cập nhật và truy vấn dữ liệu.
  * Kiểm tra dữ liệu sau khi thực hiện các chức năng.

* Áp dụng Docker để đóng gói ứng dụng:
  * Viết Dockerfile cho ứng dụng Python.
  * Build Docker Image từ source code.
  * Chạy thử Container trên máy tính.
  * Kiểm tra ứng dụng trước khi triển khai lên AWS.

* Thực hành triển khai ứng dụng trên AWS:
  * Sử dụng Amazon ECR để lưu trữ Docker Image.
  * Sử dụng Amazon ECS và AWS Fargate để chạy ứng dụng.
  * Cấu hình quyền truy cập DynamoDB cho ứng dụng.
  * Kiểm tra trạng thái Container sau khi triển khai.
  * Kiểm tra khả năng truy cập và sử dụng ứng dụng.

* Tìm hiểu cách kiểm tra và cập nhật ứng dụng thông qua CI/CD:
  * Cập nhật source code trên GitHub.
  * Theo dõi quá trình Build và Deploy.
  * Kiểm tra phiên bản ứng dụng sau khi cập nhật.
  * Xem Logs để tìm hiểu nguyên nhân khi triển khai gặp lỗi.

* Hiểu rõ hơn cách kết hợp các dịch vụ AWS trong một hệ thống:
  * Amazon ECR: Lưu trữ Docker Image.
  * Amazon ECS và Fargate: Triển khai và chạy ứng dụng.
  * Amazon DynamoDB: Lưu trữ dữ liệu.
  * AWS CodePipeline: Tự động hóa quá trình triển khai.
  * Amazon CloudWatch: Theo dõi Logs và hoạt động của hệ thống.

* Tổng hợp lại các kiến thức và kỹ năng đã học trong 12 tuần:
  * Hiểu cách sử dụng và quản lý các dịch vụ AWS.
  * Biết cách triển khai ứng dụng trên Cloud.
  * Có thêm kinh nghiệm làm việc với Docker và CI/CD.
  * Biết cách tìm tài liệu và xử lý lỗi trong quá trình thực hành.
  * Hiểu được tầm quan trọng của bảo mật, giám sát và quản lý chi phí trên AWS.

* Biết cách kiểm tra và dọn dẹp tài nguyên không còn sử dụng sau khi hoàn thành bài thực hành, hạn chế phát sinh chi phí không cần thiết.

