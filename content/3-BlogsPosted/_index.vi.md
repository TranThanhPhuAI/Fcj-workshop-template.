---
title: "Các bài blogs đã đăng"
date: 2026-11-20
weight: 3
chapter: false
pre: " <b> 3. </b> "
---


Phần này tổng hợp các bài blog mình đã đăng lên [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj).

### [Blog 1 - AWS DYNAMODB: BẢNG VẪN CÒN CAPACITY, SAO GHI VẪN BỊ THROTTLE?](3.1-Blog1/)
Bạn đã bao giờ gặp tình huống DynamoDB throttle thao tác ghi trong khi bảng rõ ràng vẫn còn capacity chưa? Bài viết này giải thích cách một Global Secondary Index xử lý không kịp có thể tạo áp lực ngược lên Base Table, cách tìm đúng thủ phạm qua `ThrottlingReasons` và CloudWatch, và vì sao muốn xử lý hot partition thì thường phải thiết kế lại key chứ không chỉ tăng capacity.

### [Blog 2 - AWS NAT GATEWAY: TRAFFIC ĐI S3/DYNAMODB ĐANG ÂM THẦM ĐỐT TIỀN CỦA BẠN](3.2-Blog2/)
Hóa đơn NAT Gateway cao bất thường rất hay đến từ traffic S3 và DynamoDB vốn không cần đi qua nó. Bài viết chỉ cách dùng Gateway VPC Endpoint miễn phí để xử lý mà không phải sửa code, lý do đôi khi traffic vẫn đi qua NAT sau khi đã tạo endpoint, và khi nào nên chọn Interface Endpoint.

### [Blog 3 - TỰ ĐỘNG HÓA PIPELINE ETL TỪ POSTGRESQL SANG AMAZON REDSHIFT VỚI AWS GLUE](3.3-Blog3/)
Script ETL viết tay thường hỏng mỗi khi schema nguồn thay đổi. Trong bài này mình xây pipeline từ PostgreSQL sang Redshift bằng AWS Glue, để Crawler và Data Catalog quản lý schema, nên khi nguồn đổi chỉ cần chạy lại Crawler. Mình cũng nói về phần cấu hình mạng và IAM, nơi hay gây lỗi nhất.