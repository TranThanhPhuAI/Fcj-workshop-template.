---
title: "Blog 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# AWS NAT GATEWAY: TRAFFIC TỚI S3/DYNAMODB ĐANG ĐỐT TIỀN MÀ KHÔNG AI ĐỂ Ý

Khi workload trong private subnet (Lambda trong VPC, ECS, EC2) đọc ghi Amazon S3 và Amazon DynamoDB liên tục, hóa đơn cuối tháng có thể xuất hiện một dòng NAT Gateway cao bất thường dù bạn không hề "gọi ra internet". Nguyên nhân có thể nằm ở chính traffic tới S3 và DynamoDB đang đi qua NAT Gateway và bị tính tiền trên từng GB, trong khi Gateway VPC Endpoint có thể xử lý cùng traffic đó mà không tốn thêm phí.

Các điểm chính cần nắm:

* NAT Gateway tính phí ở hai lớp: phí theo giờ (kể cả khi gần như không có traffic) và phí xử lý dữ liệu theo GB. Ví dụ trên trang giá VPC của AWS, mức là $0.045 mỗi giờ và $0.045 mỗi GB; giá thay đổi theo region.
* Phí xử lý dữ liệu tính cho traffic đi qua theo cả hai chiều, và tách biệt với phí truyền dữ liệu ra internet.
* Gateway VPC Endpoint cho phép truy cập S3 và DynamoDB mà không cần internet gateway hay NAT device, và không tính thêm phí (không phí theo giờ, không phí xử lý dữ liệu). Chỉ S3 và DynamoDB hỗ trợ loại endpoint này.
* Gateway Endpoint hoạt động qua route table: route với đích là prefix list do AWS quản lý, target là endpoint. Route cụ thể hơn thắng route mặc định `0.0.0.0/0 → NAT`, nên code ứng dụng không cần thay đổi.
* Tạo endpoint rồi vẫn đi qua NAT nếu chưa gắn endpoint vào đúng route table, nếu bucket S3 ở region khác (prefix list theo từng region), hoặc nếu truy cập từ on-premises/VPC khác (gateway endpoint dừng ở biên của VPC).
* Nếu NAT Gateway và tài nguyên nằm ở các Availability Zone khác nhau, phát sinh thêm phí truyền dữ liệu giữa hai bên.
* Với dịch vụ khác ngoài S3 và DynamoDB (ví dụ ECR, CloudWatch Logs, Secrets Manager), dùng Interface Endpoint: có phí theo giờ mỗi AZ và phí theo GB, nhưng với traffic đủ lớn thường rẻ hơn đi qua NAT.

Quy tắc thực tế: tạo Gateway Endpoint cho S3 và DynamoDB ngay từ đầu cho mọi VPC có private subnet. Đôi khi hóa đơn cao không vì hệ thống dùng nhiều, mà vì traffic đang đi sai đường.

## Hình ảnh 
(fcj-workshop-template-main\static\images\3-Blog\NAT Gateway.png)

![Sơ đồ so sánh NAT Gateway và Gateway Endpoint](</images/3-Blog/NAT Gateway.png>)

## Link bài post 

[Facebook] (https://www.facebook.com/share/p/1F1iUiWYay/)

## Link tà liệu 

* [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/)
* [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
* [Gateway endpoints for Amazon DynamoDB](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-ddb.html)
* [NAT gateway pricing](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-pricing.html)

## Hướng dẫn

Ví dụ dùng xuyên suốt: ứng dụng chạy trong private subnet, route table có route mặc định `0.0.0.0/0` trỏ tới NAT Gateway, và ứng dụng thường xuyên đọc ghi S3 và DynamoDB.

### Bước 1: Xác nhận chi phí đến từ NAT Gateway

* Trong Cost Explorer, NAT Gateway tạo các usage type riêng: `NatGateway-Hours` (phí giờ) và `NatGateway-Bytes` (phí xử lý dữ liệu). Nếu `NatGateway-Bytes` lớn, hãy nghi traffic đang đi qua NAT.
* Phí NAT Gateway, ENI và cross-AZ thường nằm chung ở dòng "EC2-Other", nên dễ bị bỏ qua vì tưởng nhỏ.
* Trong CloudWatch, xem metric ở namespace `AWS/NATGateway` để biết lượng dữ liệu đi qua từng NAT Gateway.

### Bước 2: Tạo Gateway Endpoint cho S3 và DynamoDB

Có thể tạo qua AWS Management Console (VPC → Endpoints → Create endpoint, chọn loại **Gateway**) hoặc AWS CLI:

```bash
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-xxxxxxxx \
  --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.<region>.s3 \
  --route-table-ids rtb-xxxxxxxx rtb-yyyyyyyy

aws ec2 create-vpc-endpoint \
  --vpc-id vpc-xxxxxxxx \
  --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.<region>.dynamodb \
  --route-table-ids rtb-xxxxxxxx rtb-yyyyyyyy
```

Thay `<region>` và các ID bằng giá trị của bạn. Điều quan trọng là liệt kê **tất cả route table của các private subnet** đang chạy workload.

### Bước 3: Kiểm tra route table

Mở route table của private subnet và xác nhận có thêm một route với đích là prefix list (dạng `pl-xxxxxxxx`) và target là `vpce-xxxxxxxx`. Route này cụ thể hơn `0.0.0.0/0 → NAT` nên traffic tới S3/DynamoDB sẽ đi qua endpoint. Subnet không thuộc route table đã gắn endpoint vẫn dùng public service endpoint, tức vẫn đi qua NAT.

### Bước 4: Kiểm tra security group và NACL

Bạn có thể tham chiếu prefix list trong rule outbound của security group. Với network ACL thì không tham chiếu được prefix list, nên nếu NACL giới hạn traffic ra ngoài, cần cho phép dải IP của dịch vụ tương ứng.

### Bước 5: Đo lại sau khi thay đổi

Theo dõi metric `AWS/NATGateway` sau khi tạo endpoint: lượng traffic tới S3/DynamoDB qua NAT phải giảm. Nếu không giảm, kiểm tra lại các nguyên nhân thường gặp: chưa gắn đúng route table, bucket ở region khác, hoặc traffic đến từ on-premises/VPC khác.

### Bước 6: Các lưu ý khác

* **Cross-AZ:** nếu tài nguyên gửi hoặc nhận nhiều traffic qua AZ, hãy đặt chúng cùng AZ với NAT Gateway. Đây là trade-off giữa chi phí và độ sẵn sàng: một NAT cho nhiều AZ rẻ hơn về phí giờ nhưng phát sinh phí cross-AZ.
* **Dịch vụ khác:** với ECR, CloudWatch Logs, Secrets Manager..., cân nhắc Interface Endpoint (phí $0.01 mỗi endpoint mỗi AZ mỗi giờ cộng $0.01 mỗi GB xử lý trong ví dụ trên trang giá), và tính điểm hòa vốn so với NAT thay vì tạo bừa.
* **Bài học thiết kế:** đừng coi NAT Gateway là "ống nước miễn phí". Mỗi GB đi qua đều có giá, kể cả khi đích đến là một dịch vụ nằm ngay trong AWS.
