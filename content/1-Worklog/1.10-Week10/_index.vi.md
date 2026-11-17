---
title: "Worklog Tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

* Tìm hiểu Docker và cách đóng gói ứng dụng thành Container.
* Biết cách tạo Docker Image và chạy Container trên máy tính.
* Tìm hiểu Amazon ECR và cách lưu trữ Docker Image trên AWS.
* Thực hành triển khai ứng dụng bằng Amazon ECS và AWS Fargate.
* Tìm hiểu cách kiểm tra và quản lý ứng dụng Container trên AWS.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Tìm hiểu Docker và cách hoạt động của Container. <br> - Tìm hiểu các thành phần cơ bản: <br>&emsp; + Docker Image. <br>&emsp; + Docker Container. <br>&emsp; + Dockerfile. <br> - **Thực hành:** <br>&emsp; + Cài đặt Docker Desktop. <br>&emsp; + Chạy thử một Container đơn giản. | 16/11/2026 | 16/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu cách tạo Docker Image từ Dockerfile. <br> - Tìm hiểu các lệnh Docker cơ bản. <br> - **Thực hành:** <br>&emsp; + Tạo ứng dụng web đơn giản bằng Python. <br>&emsp; + Viết Dockerfile cho ứng dụng. <br>&emsp; + Build Docker Image và chạy thử trên máy. <br>&emsp; + Kiểm tra ứng dụng qua trình duyệt. | 17/11/2026 | 17/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu Amazon ECR và cách lưu trữ Docker Image. <br> - Tìm hiểu cách kết nối Docker với Amazon ECR. <br> - **Thực hành:** <br>&emsp; + Tạo Repository trên Amazon ECR. <br>&emsp; + Đăng nhập ECR bằng Docker. <br>&emsp; + Tag và Push Docker Image lên ECR. <br>&emsp; + Kiểm tra Image đã được lưu trên AWS. | 18/11/2026 | 18/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu Amazon ECS và AWS Fargate. <br> - Tìm hiểu các thành phần: <br>&emsp; + ECS Cluster. <br>&emsp; + Task Definition. <br>&emsp; + ECS Service. <br> - **Thực hành:** <br>&emsp; + Tạo ECS Cluster sử dụng Fargate. <br>&emsp; + Tạo Task Definition từ Image trên ECR. <br>&emsp; + Cấu hình CPU và Memory cho Container. | 19/11/2026 | 19/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tiếp tục thực hành triển khai ứng dụng trên Amazon ECS. <br> - **Thực hành:** <br>&emsp; + Tạo ECS Service sử dụng Fargate. <br>&emsp; + Cấu hình mạng và Security Group. <br>&emsp; + Kiểm tra trạng thái Container. <br>&emsp; + Truy cập và kiểm tra ứng dụng đã triển khai. <br> - Tổng hợp nội dung đã học và xóa các tài nguyên không còn sử dụng. | 20/11/2026 | 20/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được trong tuần 10

* Hiểu Docker là công cụ giúp đóng gói ứng dụng cùng các thành phần cần thiết để chạy trong môi trường Container.

* Nắm được các thành phần cơ bản của Docker:
  * Docker Image: chứa ứng dụng và các thành phần cần thiết để tạo Container.
  * Docker Container: môi trường dùng để chạy ứng dụng từ Docker Image.
  * Dockerfile: file chứa các lệnh để tạo Docker Image.
  * Docker Hub: nơi lưu trữ và chia sẻ Docker Image.

* Biết cách sử dụng Docker trên máy tính:
  * Cài đặt và kiểm tra Docker Desktop.
  * Dùng lệnh `docker pull` để tải Image.
  * Dùng `docker build` để tạo Image từ Dockerfile.
  * Dùng `docker run` để chạy Container.
  * Kiểm tra và dừng các Container không còn sử dụng.

* Thực hành đóng gói ứng dụng bằng Docker:
  * Tạo ứng dụng web đơn giản bằng Python.
  * Viết Dockerfile để cấu hình môi trường chạy ứng dụng.
  * Build Docker Image từ source code.
  * Chạy thử Container trên máy tính.
  * Kiểm tra ứng dụng thông qua trình duyệt.

* Tìm hiểu Amazon ECR và cách quản lý Docker Image trên AWS:
  * Amazon ECR là dịch vụ lưu trữ và quản lý Container Image.
  * Tạo Repository để lưu Docker Image.
  * Dùng Docker để đăng nhập Amazon ECR.
  * Tag và Push Image từ máy tính lên ECR.
  * Kiểm tra danh sách Image đã tải lên.

* Hiểu Amazon ECS và AWS Fargate:
  * Amazon ECS: dịch vụ quản lý và triển khai Container trên AWS.
  * AWS Fargate: cho phép chạy Container mà không cần trực tiếp quản lý máy chủ.
  * ECS Cluster: nhóm tài nguyên logic dùng để quản lý các Task và Service.
  * Task Definition: chứa thông tin cấu hình để chạy Container.
  * ECS Service: quản lý và duy trì số lượng Task đang chạy theo cấu hình.

* Thực hành triển khai ứng dụng trên Amazon ECS:
  * Tạo ECS Cluster sử dụng AWS Fargate.
  * Tạo Task Definition và chọn Docker Image từ ECR.
  * Cấu hình CPU, Memory và Container Port.
  * Tạo ECS Service để chạy ứng dụng.
  * Kiểm tra trạng thái Task và Container.

* Biết cách kiểm tra ứng dụng sau khi triển khai:
  * Xem trạng thái Running hoặc Stopped của Task.
  * Kiểm tra cấu hình mạng và Security Group.
  * Truy cập ứng dụng thông qua địa chỉ đã cấu hình.
  * Xem Logs khi Container không khởi chạy thành công.

* Hiểu rõ hơn quy trình triển khai ứng dụng bằng Container trên AWS:
  * Viết ứng dụng và tạo Dockerfile.
  * Build Docker Image trên máy tính.
  * Push Image lên Amazon ECR.
  * Dùng Amazon ECS và Fargate để chạy ứng dụng.
  * Kiểm tra và quản lý ứng dụng sau khi triển khai.

* Biết cách kiểm tra và xóa ECS Service, Task, Cluster và Image không còn sử dụng để hạn chế phát sinh chi phí trên AWS.