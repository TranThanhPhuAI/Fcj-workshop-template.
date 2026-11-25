---
title: "Blog 3"
date: 2026-11-23
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# TỰ ĐỘNG HÓA PIPELINE ETL TỪ POSTGRESQL SANG AMAZON REDSHIFT VỚI AWS GLUE

Chuyển dữ liệu từ cơ sở dữ liệu giao dịch sang data warehouse thường dẫn tới một đống script viết tay, và chúng dễ hỏng mỗi khi schema nguồn thay đổi. AWS Glue giúp đơn giản hóa việc chuẩn bị, tích hợp và chuyển đổi dữ liệu phục vụ phân tích mà không cần quản lý hạ tầng. Kết hợp Crawler, Data Catalog và ETL Job, bạn có thể xây dựng pipeline từ RDS PostgreSQL sang Amazon Redshift thích ứng với thay đổi schema mà gần như không phải sửa code.

Các điểm chính cần nắm:

* AWS Glue Crawler tự động quét các nguồn dữ liệu (Amazon S3, RDS PostgreSQL, Amazon Redshift) để trích xuất schema.
* AWS Glue Data Catalog là kho metadata tập trung, quản lý thông tin schema và lưu trữ các phiên bản (versioning) của bảng.
* AWS Glue ETL Job trích xuất, biến đổi và ghi dữ liệu từ nguồn sang đích dựa trên metadata lưu trong Data Catalog.
* Crawler có thể tùy biến hành vi: incremental crawls, quản lý thay đổi schema, partition indexes, tăng tốc crawl bằng S3 event notifications.
* Khi bảng nguồn có thêm cột mới, chạy lại Crawler sẽ tạo phiên bản schema mới trong Data Catalog và vẫn giữ phiên bản cũ, nên không cần sửa code ETL thủ công.
* Dùng Exclude Pattern để bỏ qua các bảng quá lớn hoặc không liên quan đến mục đích phân tích.
* Kết nối mạng là điểm dễ lỗi: Glue cần JDBC connection, IAM Role, Security Group mở đúng cổng (5432 cho PostgreSQL, 5439 cho Redshift) và S3 VPC Endpoint.

Quy tắc thực tế: để Crawler quản lý schema, để ETL Job đọc schema từ Data Catalog. Khi nguồn thay đổi, bạn chạy lại Crawler thay vì viết lại code.

## Hình ảnh
(fcj-workshop-template-main\static\images\3-Blog\AWS Glue.png)

![Sơ đồ kiến trúc AWS Glue](</images/3-Blog/Tự động hóa Pipeline ETL từ PostgreSQL sang Amazon Redshift với AWS Glue.png>)

## Link bài post

[Facebook](https://www.facebook.com/share/p/xxxxxxxxxx/)

## Link tài liệu

* [AWS Glue](</images/3-Blog/Tự động hóa Pipeline ETL từ PostgreSQL sang Amazon Redshift với AWS Glue.png>)
* [Customizing crawler behavior](https://docs.aws.amazon.com/glue/latest/dg/crawler-configuration.html)
* [Video hướng dẫn](https://www.youtube.com/watch?v=obUopB5sJ8A)

## Hướng dẫn

Ví dụ dùng xuyên suốt: chuyển các bảng nghiệp vụ (`stores`, `staffs`, `categories`, ...) từ RDS PostgreSQL sang Amazon Redshift để phân tích, bỏ qua `orders` và `order_items`.

### Bước 1: Thiết lập kết nối mạng và bảo mật

* Trong AWS Glue, tạo hai JDBC Connection: một tới RDS PostgreSQL, một tới Amazon Redshift. Chuỗi kết nối PostgreSQL có dạng:

```text
jdbc:postgresql://<endpoint>:<port>/<database>
```

* Gán IAM Role cho Glue gồm `AWSGlueServiceRole` và quyền truy cập RDS, S3.
* Mở cổng trên Security Group: `5432` cho PostgreSQL và `5439` cho Redshift.
* Tạo S3 VPC Endpoint để Glue giao tiếp riêng tư với S3.

### Bước 2: Cấu hình Glue Crawler

* Trỏ Crawler tới RDS PostgreSQL thông qua JDBC connection.
* Khai báo đường dẫn dữ liệu dạng `databasename/schemaname/tablename`, ví dụ `postgres/bike_store/stores`.
* Thêm Exclude Pattern cho các bảng không muốn chuyển, như `orders` và `order_items`.
* Chạy Crawler. Schema các bảng sẽ được ghi vào Glue Data Catalog.

### Bước 3: Xử lý thay đổi schema tự động

* Giả sử bảng nguồn `staffs` được thêm 2 cột mới: `new_column` và `new_column_1`.
* Chạy lại Crawler thay vì sửa code ETL.
* Mở bảng trong Data Catalog và kiểm tra các phiên bản: Version 1 chứa schema mới, Version 0 vẫn được giữ lại.

### Bước 4: Chạy Glue ETL Job

* Tạo ETL Job tham chiếu tới các bảng trong Data Catalog, không hard-code schema.
* Job trích xuất dữ liệu từ RDS PostgreSQL và nạp thẳng vào Amazon Redshift.
* Chạy Job, sau đó truy vấn Redshift để xác nhận dữ liệu và các cột đã về đầy đủ.

### Bước 5: Các lưu ý khác

* **Chi phí và phạm vi:** chỉ crawl những gì cần thiết. Exclude Pattern và incremental crawls giúp giảm thời gian chạy và chi phí.
* **Lỗi kết nối:** nếu Crawler hoặc Job không kết nối được, kiểm tra trước các cổng Security Group, IAM Role và S3 VPC Endpoint.
* **Bài học thiết kế:** coi Data Catalog là nguồn sự thật duy nhất về schema, để thay đổi schema chỉ cần chạy lại Crawler chứ không phải sửa code.