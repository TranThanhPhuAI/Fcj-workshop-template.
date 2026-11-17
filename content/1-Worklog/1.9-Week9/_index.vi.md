---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 9:

* Tìm hiểu AWS CloudFormation và cách tự động triển khai tài nguyên trên AWS.
* Hiểu cách sử dụng CloudFormation Template và Stack.
* Làm quen với cách viết file YAML để cấu hình tài nguyên AWS.
* Thực hành tạo, cập nhật và quản lý tài nguyên bằng CloudFormation.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2 | - Tìm hiểu AWS CloudFormation và cách hoạt động.<br> - Tìm hiểu mô hình Infrastructure as Code (IaC).<br> - Tìm hiểu các thành phần cơ bản:<br>&emsp; + Template.<br>&emsp; + Stack.<br>&emsp; + Stack Events.<br> - Tìm hiểu cách CloudFormation tự động tạo tài nguyên trên AWS. | 09/11/2026 | 09/11/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | - Tìm hiểu cách viết CloudFormation Template bằng YAML.<br> - Tìm hiểu các thành phần trong Template:<br>&emsp; + Parameters.<br>&emsp; + Resources.<br>&emsp; + Outputs.<br> - **Thực hành:**<br>&emsp; + Tạo file YAML đơn giản.<br>&emsp; + Viết cấu hình tạo S3 Bucket bằng CloudFormation. | 10/11/2026 | 10/11/2026 | https://cloudjourney.awsstudygroup.com/ |
| 4 | - Tìm hiểu cách tạo CloudFormation Stack.<br> - **Thực hành:**<br>&emsp; + Upload file YAML lên CloudFormation.<br>&emsp; + Tạo Stack từ Template.<br>&emsp; + Kiểm tra trạng thái CREATE_COMPLETE.<br>&emsp; + Kiểm tra tài nguyên được tạo từ Stack. | 11/11/2026 | 11/11/2026 | https://cloudjourney.awsstudygroup.com/ |
| 5 | - Tìm hiểu cách cập nhật CloudFormation Stack.<br> - Tìm hiểu Change Sets và Stack Events.<br> - **Thực hành:**<br>&emsp; + Chỉnh sửa nội dung file YAML.<br>&emsp; + Cập nhật Stack đã tạo.<br>&emsp; + Kiểm tra thay đổi và trạng thái Stack.<br> - Tìm hiểu một số lỗi khi triển khai Template. | 12/11/2026 | 12/11/2026 | https://cloudjourney.awsstudygroup.com/ |
| 6 | - Tìm hiểu cách quản lý và xóa CloudFormation Stack.<br> - **Thực hành:**<br>&emsp; + Kiểm tra lại các tài nguyên trong Stack.<br>&emsp; + Xem Stack Events và Outputs.<br>&emsp; + Xóa Stack sau khi thực hành.<br>&emsp; + Kiểm tra các tài nguyên đã được xóa.<br> - Tổng hợp lại kiến thức đã học trong tuần. | 13/11/2026 | 13/11/2026 | https://cloudjourney.awsstudygroup.com/ |


### Kết quả đạt được tuần 9:

* Hiểu được AWS CloudFormation là dịch vụ giúp tự động tạo và quản lý tài nguyên trên AWS thông qua các file cấu hình.

* Nắm được khái niệm Infrastructure as Code (IaC):
  * Sử dụng code để mô tả và triển khai hạ tầng.
  * Giảm bớt các thao tác cấu hình thủ công.
  * Có thể sử dụng lại Template để triển khai tài nguyên nhiều lần.

* Hiểu được các thành phần cơ bản của CloudFormation:
  * Template: File chứa thông tin cấu hình tài nguyên AWS.
  * Stack: Nhóm các tài nguyên được CloudFormation quản lý.
  * Stack Events: Hiển thị quá trình tạo, cập nhật và xóa tài nguyên.
  * Change Sets: Cho phép xem trước các thay đổi trước khi cập nhật Stack.

* Biết cách viết CloudFormation Template bằng YAML:
  * Parameters: Khai báo các giá trị đầu vào cho Template.
  * Resources: Xác định các tài nguyên cần tạo trên AWS.
  * Outputs: Hiển thị các thông tin đầu ra sau khi triển khai.
  * Hiểu cách các thành phần trong Template liên kết với nhau.

* Thực hành tạo và triển khai CloudFormation Stack:
  * Tạo file YAML để cấu hình S3 Bucket.
  * Upload Template lên CloudFormation.
  * Tạo Stack từ Template đã chuẩn bị.
  * Kiểm tra trạng thái CREATE_COMPLETE.
  * Kiểm tra tài nguyên được tạo trên AWS Console.

* Tìm hiểu cách cập nhật tài nguyên bằng CloudFormation:
  * Chỉnh sửa cấu hình trong file YAML.
  * Cập nhật Stack bằng Template mới.
  * Xem các thay đổi thông qua Change Sets.
  * Theo dõi trạng thái cập nhật trong Stack Events.

* Biết cách kiểm tra một số lỗi thường gặp khi sử dụng CloudFormation:
  * File YAML bị sai cú pháp.
  * Thiếu thông tin cấu hình trong Template.
  * Tài khoản không đủ quyền tạo tài nguyên.
  * Stack không thể triển khai và chuyển sang trạng thái lỗi.

* Tìm hiểu cách quản lý và xóa tài nguyên bằng CloudFormation:
  * Kiểm tra danh sách tài nguyên trong Stack.
  * Xem thông tin Outputs và Events.
  * Xóa Stack khi không còn sử dụng.
  * Kiểm tra và dọn dẹp các tài nguyên còn lại sau khi xóa Stack.

* Hiểu rõ hơn lợi ích của CloudFormation trong việc tự động hóa quá trình triển khai và quản lý hạ tầng AWS.