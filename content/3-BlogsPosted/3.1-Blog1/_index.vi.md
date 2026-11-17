---
title: "Blog 1"
date: 2026-11-15
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---


# AWS DYNAMODB: TABLE CÒN CAPACITY, VÌ SAO WRITE VẪN BỊ THROTTLING?

Khi vận hành Amazon DynamoDB, bạn có thể gặp tình huống ứng dụng liên tục ghi dữ liệu vào Base Table, CloudWatch cho thấy bảng vẫn còn write capacity, nhưng API thỉnh thoảng trả về `ThrottlingException` hoặc `ProvisionedThroughputExceededException`. Phản xạ đầu tiên thường là tăng Write Capacity hoặc chuyển sang On-Demand, nhưng chưa chắc đó là nguyên nhân: một Global Secondary Index (GSI) có thể đang khiến chính thao tác ghi vào Base Table bị throttling.

Các điểm chính cần nắm:

* DynamoDB cập nhật GSI bất đồng bộ (eventual consistency). Khi GSI không đủ khả năng xử lý các cập nhật phát sinh từ Base Table, DynamoDB sẽ throttle thao tác ghi vào Base Table để duy trì tính nhất quán → hiện tượng **GSI back-pressure**.
* Mỗi GSI có Partition Key, cách phân phối dữ liệu và giới hạn throughput riêng. Base Table phân phối đều (ví dụ theo `customerId`) không đảm bảo GSI cũng phân phối đều.
* GSI dùng thuộc tính có cardinality thấp (như `status`: `PENDING`, `PROCESSING`, `COMPLETED`) làm Partition Key dễ tạo hot partition khi workload ghi lớn.
* Khi giá trị `status` thay đổi, DynamoDB thực hiện hai thao tác ghi trên GSI: xóa index entry của status cũ và ghi index entry của status mới → workload liên tục đổi trạng thái tiêu thụ write capacity của GSI nhiều hơn dự tính.
* Thông tin chẩn đoán nằm trong `ThrottlingReasons` của exception, gồm `reason` (loại giới hạn) và `resource` (ARN của Table hoặc Index gây throttling). Resource gây throttling có thể khác với resource mà ứng dụng đang trực tiếp ghi.
* Tăng capacity hoặc chuyển sang On-Demand không giải quyết được hot partition: giới hạn theo partition/key range áp dụng cho cả bảng provisioned lẫn on-demand.
* Có thể kiểm tra bằng CloudWatch (`ConsumedWriteCapacityUnits`, `WriteProvisionedThroughputThrottleEvents`, `WriteKeyRangeThroughputThrottleEvents`) và CloudWatch Contributor Insights.

Điều này đặc biệt quan trọng khi bạn thiết kế GSI cho workload ghi lớn: một bottleneck trong data model có thể trở thành bottleneck của toàn bộ write path, nên hãy xác định đúng resource và đúng loại giới hạn trước khi tăng capacity hay thay đổi data model.

## Hình ảnh

![Sơ đồ GSI back-pressure làm throttle write vào base table](https://github.com/thanhphu12/thanhphu12/blob/main/dynamodb_gsi_throttling.png)

## Links bài post

[Facebook] (https://www.facebook.com/share/p/1C5yn961ca/)

## Links tà liệu 

* [Understanding GSI write throttling and back pressure](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/gsi-throttling.html)
* [Diagnosing throttling](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/throttling-diagnosing-workflow.html)
* [Key range throughput exceeded](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/throttling-key-range-limit-exceeded-mitigation.html)
* [Global Secondary Indexes – Provisioned throughput considerations](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)
* [Enhanced throttling observability in Amazon DynamoDB](https://aws.amazon.com/blogs/database/enhanced-throttling-observability-in-amazon-dynamodb/)

## Hướng dẫn

Ví dụ dùng xuyên suốt: hệ thống quản lý đơn hàng với Base Table `Orders` (Partition Key `customerId`, Sort Key `orderId`) và GSI `StatusIndex` (Partition Key `status`, Sort Key `createdAt`). Ứng dụng thường xuyên cập nhật trạng thái đơn hàng.

### Bước 1: Đọc ThrottlingReasons trong exception

Thay vì chỉ nhìn biểu đồ tổng Write Capacity, hãy kiểm tra `ThrottlingReasons`:

```json
{
  "ThrottlingReasons": [
    {
      "reason": "IndexWriteKeyRangeThroughputExceeded",
      "resource": "arn:aws:dynamodb:us-east-1:123456789012:table/Orders/index/StatusIndex"
    }
  ]
}
```

Đây là ví dụ minh họa, nhưng nó cho thấy hai điều:

* `IndexWriteKeyRangeThroughputExceeded`: write throughput tại một key range (partition) của GSI đã vượt giới hạn.
* ARN trỏ tới `StatusIndex`, không phải Base Table.

Lúc này, vấn đề cần điều tra là phân phối write trên GSI, thay vì mặc định kết luận Base Table thiếu capacity.

### Bước 2: Kiểm tra metric theo đúng GSI

Xem metric của đúng GSI được nêu trong `resource`, không chỉ metric tổng của Base Table:

* `ConsumedWriteCapacityUnits`: write capacity đã tiêu thụ.
* `WriteProvisionedThroughputThrottleEvents`: throttling do vượt provisioned capacity.
* `WriteKeyRangeThroughputThrottleEvents`: throttling do vượt giới hạn partition.
* CloudWatch Contributor Insights (chế độ *Throttled keys*): xác định các key thường xuyên bị throttle, với chi phí thấp vì chỉ xử lý khi có throttling.

### Bước 3: Xác định đúng trường hợp

| Reason | Ý nghĩa | Hướng xử lý |
|---|---|---|
| `IndexWriteProvisionedThroughputExceeded` | GSI thiếu Provisioned Write Capacity | Tăng Provisioned WCU của GSI hoặc điều chỉnh Auto Scaling |
| `IndexWriteKeyRangeThroughputExceeded` | GSI gặp hot partition (key range vượt giới hạn) | Xem lại data model, xem Bước 4 |
| `IndexWriteMaxOnDemandThroughputExceeded` | Vượt mức throughput tối đa đã cấu hình cho bảng on-demand | Kiểm tra và điều chỉnh mức tối đa |
| `IndexWriteAccountLimitExceeded` | Vượt giới hạn throughput của account theo region | Kiểm tra giới hạn account |

### Bước 4: Xử lý hot partition trên GSI

Giới hạn theo partition áp dụng cho cả provisioned lẫn on-demand, nên tăng tổng capacity hoặc chuyển sang On-Demand không đảm bảo giải quyết được nếu lưu lượng vẫn dồn vào một số partition. DynamoDB có cơ chế tự thích nghi như split-for-heat; nếu throttling chỉ kéo dài ngắn rồi tự hết, có thể bảng đã tự điều chỉnh. Nếu throttling kéo dài, hãy xem lại data model:

* Thiết kế lại GSI Partition Key để phân phối write đồng đều hơn.
* Dùng composite key kết hợp thuộc tính có cardinality cao, ví dụ `ACTIVE#customerId`.
* Áp dụng write sharding nếu phù hợp với access pattern, ví dụ `status#shardId`.
* Tối ưu GSI projection: cập nhật các attribute không được project vào GSI sẽ không phát sinh write lên GSI đó.

Các phương án này đều có trade-off: khi đọc phải query từng shard rồi tổng hợp kết quả ở application, thậm chí phải thay đổi application logic và data model. Lưu ý chỉ thêm Sort Key vào GSI không có nghĩa là write đã được phân phối đều. Vì vậy, đừng thay đổi data model trước khi xác định chính xác nguyên nhân throttling.

### Bước 5: Bài học về system design

* Đánh giá khả năng phân phối dữ liệu của từng GSI, không chỉ của Base Table.
* Cân nhắc kỹ các thuộc tính có cardinality thấp như `status`, `type`, `category` hoặc boolean trước khi dùng làm GSI Partition Key cho workload có write throughput lớn.
* Khi gặp throttling, hãy tìm đúng resource và đúng loại giới hạn trước khi tăng capacity.
