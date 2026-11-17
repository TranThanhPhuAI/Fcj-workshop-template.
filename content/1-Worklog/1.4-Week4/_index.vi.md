---
title: "Worklog Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Tìm hiểu về Amazon S3 và cách lưu trữ dữ liệu trên AWS.
* Biết cách tạo, quản lý và phân quyền truy cập S3 Bucket.
* Tìm hiểu cách sử dụng S3 để triển khai website tĩnh.
* Thực hành upload dữ liệu và cấu hình Static Website Hosting.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2 | - Tìm hiểu Amazon S3 và cách hoạt động.<br> - Tìm hiểu các thành phần cơ bản:<br>&emsp; + Bucket và Object.<br>&emsp; + S3 Storage Classes.<br>&emsp; + S3 Versioning.<br> - **Thực hành:** Tạo S3 Bucket và upload file lên AWS. | 05/10/2026 | 05/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | - Tìm hiểu cách quản lý file trên Amazon S3.<br> - Tìm hiểu cách phân quyền truy cập Bucket.<br> - **Thực hành:**<br>&emsp; + Upload và Download file.<br>&emsp; + Tạo Folder trên S3.<br>&emsp; + Bật Versioning và kiểm tra các phiên bản của file. | 06/10/2026 | 06/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 4 | - Tìm hiểu cách Hosting Website bằng Amazon S3.<br> - Tìm hiểu Static Website Hosting và Bucket Policy.<br> - **Thực hành:**<br>&emsp; + Tạo website HTML đơn giản.<br>&emsp; + Upload các file website lên S3.<br>&emsp; + Cấu hình Static Website Hosting. | 07/10/2026 | 07/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 5 | - Tiếp tục thực hành triển khai website trên S3.<br> - Tìm hiểu Block Public Access và quyền truy cập website.<br> - **Thực hành:**<br>&emsp; + Cấu hình Bucket Policy cho website.<br>&emsp; + Truy cập website bằng S3 Website Endpoint.<br>&emsp; + Chỉnh sửa và cập nhật nội dung website. | 08/10/2026 | 08/10/2026 | https://cloudjourney.awsstudygroup.com/ |
| 6 | - Tìm hiểu thêm về bảo mật dữ liệu trên Amazon S3.<br> - **Thực hành:**<br>&emsp; + Kiểm tra lại website đã tạo.<br>&emsp; + Kiểm tra quyền truy cập và các file trong Bucket.<br>&emsp; + Tìm hiểu cách xử lý lỗi Access Denied.<br> - Tổng hợp nội dung đã học và dọn dẹp tài nguyên không sử dụng. | 09/10/2026 | 09/10/2026 | https://cloudjourney.awsstudygroup.com/ |


### Kết quả đạt được tuần 4:

* Hiểu được Amazon S3 là dịch vụ lưu trữ dữ liệu trên AWS, có thể dùng để lưu trữ file, hình ảnh và các dữ liệu khác.

* Nắm được các thành phần cơ bản của Amazon S3:
  * Bucket: Nơi chứa các Object trên S3.
  * Object: Các file và dữ liệu được lưu trữ trong Bucket.
  * Storage Classes: Các lớp lưu trữ phù hợp với từng nhu cầu sử dụng.
  * Versioning: Lưu lại nhiều phiên bản của một Object khi có thay đổi.

* Biết cách tạo và quản lý S3 Bucket:
  * Tạo Bucket và lựa chọn Region.
  * Upload và Download file.
  * Tạo Folder để sắp xếp dữ liệu.
  * Bật Versioning và kiểm tra các phiên bản của file.

* Tìm hiểu về cách phân quyền và bảo mật dữ liệu trên S3:
  * S3 Bucket Policy: Thiết lập quyền truy cập vào Bucket.
  * Block Public Access: Hạn chế việc truy cập công khai.
  * Phân biệt dữ liệu được phép truy cập Public và Private.

* Thực hành triển khai website tĩnh trên Amazon S3:
  * Tạo website đơn giản bằng HTML và CSS.
  * Upload các file website lên S3 Bucket.
  * Cấu hình Static Website Hosting.
  * Thiết lập quyền đọc công khai cho các file cần thiết của website.
  * Truy cập website thông qua S3 Website Endpoint.

* Biết cách chỉnh sửa và cập nhật nội dung website:
  * Thay đổi nội dung file HTML.
  * Upload lại file lên S3.
  * Kiểm tra nội dung website sau khi cập nhật.

* Tìm hiểu một số lỗi thường gặp khi sử dụng S3:
  * Access Denied do chưa cấu hình quyền truy cập phù hợp.
  * Website không hiển thị do thiếu file index.html.
  * Không truy cập được file khi Bucket Policy chưa đúng.

* Hiểu rõ hơn cách sử dụng Amazon S3 để lưu trữ dữ liệu và triển khai một website tĩnh mà không cần tự quản lý máy chủ.

* Biết cách kiểm tra và xóa những tài nguyên không còn sử dụng sau khi hoàn thành bài lab để hạn chế phát sinh chi phí.