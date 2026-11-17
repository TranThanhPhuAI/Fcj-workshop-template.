---
title: "Worklog Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 11:

* Tìm hiểu CI/CD và cách tự động hóa quá trình triển khai ứng dụng trên AWS.
* Hiểu cách hoạt động của AWS CodePipeline và AWS CodeBuild.
* Biết cách kết nối GitHub với các dịch vụ CI/CD trên AWS.
* Thực hành tạo Pipeline để tự động build và triển khai ứng dụng lên Amazon ECS.
* Tìm hiểu cách kiểm tra và xử lý lỗi trong quá trình triển khai.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2 | - Tìm hiểu CI/CD và cách hoạt động.<br> - Phân biệt Continuous Integration và Continuous Delivery.<br> - Tìm hiểu các dịch vụ:<br>&emsp; + AWS CodePipeline.<br>&emsp; + AWS CodeBuild.<br>&emsp; + AWS CodeDeploy.<br> - Tìm hiểu quy trình tự động triển khai ứng dụng trên AWS. | 23/11/2026 | 23/11/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | - Tìm hiểu cách sử dụng GitHub để quản lý source code.<br> - Tìm hiểu file buildspec.yml trong AWS CodeBuild.<br> - **Thực hành:**<br>&emsp; + Tạo Repository trên GitHub.<br>&emsp; + Đưa source code ứng dụng lên GitHub.<br>&emsp; + Viết file buildspec.yml để cấu hình quá trình Build. | 24/11/2026 | 24/11/2026 | https://cloudjourney.awsstudygroup.com/ |
| 4 | - Tìm hiểu cách tạo Build Project trên AWS CodeBuild.<br> - **Thực hành:**<br>&emsp; + Tạo CodeBuild Project.<br>&emsp; + Kết nối với Repository trên GitHub.<br>&emsp; + Cấu hình Build Docker Image và Push lên ECR.<br>&emsp; + Chạy thử và kiểm tra Build Logs. | 25/11/2026 | 25/11/2026 | https://cloudjourney.awsstudygroup.com/ |
| 5 | - Tìm hiểu cách tạo Pipeline trên AWS CodePipeline.<br> - **Thực hành:**<br>&emsp; + Tạo Pipeline kết nối với GitHub.<br>&emsp; + Thêm Build Stage sử dụng CodeBuild.<br>&emsp; + Cấu hình Deploy Stage lên Amazon ECS.<br>&emsp; + Kiểm tra trạng thái các Stage khi chạy Pipeline. | 26/11/2026 | 26/11/2026 | https://cloudjourney.awsstudygroup.com/ |
| 6 | - Tiếp tục thực hành và kiểm tra Pipeline đã tạo.<br> - **Thực hành:**<br>&emsp; + Thay đổi source code và Push lên GitHub.<br>&emsp; + Kiểm tra Pipeline có tự động chạy hay không.<br>&emsp; + Kiểm tra ứng dụng sau khi cập nhật trên ECS.<br>&emsp; + Xem Logs và tìm hiểu lỗi nếu Pipeline chạy thất bại.<br> - Tổng hợp nội dung đã học và dọn dẹp tài nguyên không sử dụng. | 27/11/2026 | 27/11/2026 | https://cloudjourney.awsstudygroup.com/ |


### Kết quả đạt được tuần 11:

* Hiểu được CI/CD là phương pháp giúp tự động hóa quá trình xây dựng, kiểm tra và triển khai ứng dụng, giảm bớt các thao tác thủ công.

* Nắm được các khái niệm cơ bản của CI/CD:
  * Continuous Integration (CI): Tự động tích hợp và kiểm tra code khi có thay đổi.
  * Continuous Delivery (CD): Chuẩn bị ứng dụng để có thể triển khai sau khi hoàn thành các bước kiểm tra.
  * Continuous Deployment: Tự động đưa các thay đổi lên môi trường triển khai khi đáp ứng các điều kiện đã thiết lập.

* Hiểu được vai trò của các dịch vụ CI/CD trên AWS:
  * AWS CodePipeline: Quản lý và tự động hóa các bước trong quy trình triển khai.
  * AWS CodeBuild: Tự động build và kiểm tra source code.
  * AWS CodeDeploy: Hỗ trợ tự động triển khai ứng dụng lên các môi trường được hỗ trợ.

* Biết cách sử dụng GitHub để quản lý source code:
  * Tạo Repository và đưa code lên GitHub.
  * Sử dụng Git để cập nhật source code.
  * Tìm hiểu cách kết nối GitHub với AWS.
  * Hiểu cách Pipeline nhận biết những thay đổi trong Repository.

* Tìm hiểu và thực hành sử dụng AWS CodeBuild:
  * Tạo Build Project trên AWS Console.
  * Cấu hình nguồn code từ GitHub.
  * Sử dụng file buildspec.yml để thiết lập các bước build.
  * Build Docker Image và đưa Image lên Amazon ECR.
  * Kiểm tra Build Logs và trạng thái build.

* Biết cách tạo và cấu hình AWS CodePipeline:
  * Source Stage: Lấy source code từ GitHub.
  * Build Stage: Sử dụng CodeBuild để build ứng dụng.
  * Deploy Stage: Triển khai phiên bản ứng dụng mới lên Amazon ECS.
  * Kiểm tra trạng thái của từng Stage khi Pipeline chạy.

* Thực hành kiểm tra quá trình tự động triển khai ứng dụng:
  * Thay đổi nội dung source code trên máy tính.
  * Push code mới lên GitHub.
  * Theo dõi Pipeline tự động thực hiện các bước build và deploy.
  * Kiểm tra ứng dụng trên ECS sau khi cập nhật.

* Tìm hiểu một số lỗi thường gặp khi sử dụng CI/CD:
  * CodeBuild không lấy được source code.
  * File buildspec.yml bị sai cấu hình.
  * Không đủ quyền truy cập Amazon ECR hoặc ECS.
  * Pipeline bị lỗi tại Build Stage hoặc Deploy Stage.
  * Biết cách xem Logs để tìm nguyên nhân và sửa lỗi.

* Hiểu rõ hơn cách kết hợp các dịch vụ AWS trong quy trình CI/CD:
  * GitHub dùng để lưu trữ source code.
  * CodePipeline quản lý quá trình tự động triển khai.
  * CodeBuild thực hiện build Docker Image.
  * Amazon ECR lưu trữ Image.
  * Amazon ECS chạy phiên bản ứng dụng mới.

* Biết cách kiểm tra và dọn dẹp các tài nguyên không còn sử dụng sau khi thực hành để hạn chế phát sinh chi phí trên AWS.


