---
title: "Worklog Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

* Thiết kế và hoàn thiện kiến trúc AWS cho dự án CoupleLife AI (tên cũ: LoveSpot).
* Ước tính, đối chiếu và tối ưu chi phí vận hành hệ thống.
* Hoàn thiện sơ đồ kiến trúc và tài liệu phục vụ báo cáo cuối kỳ.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Rà soát chức năng CoupleLife AI để xác định thành phần cần triển khai <br> - Liệt kê yêu cầu về hiệu năng, tính sẵn sàng, bảo mật và ngân sách | 23/11/2026 | 23/11/2026 | - |
| 3 | - Phác thảo kiến trúc tổng thể: VPC, public/private subnet, ALB, EC2, RDS, S3 <br> - So sánh các phương án triển khai (EC2, ECS, Lambda) về chi phí và độ phức tạp | 24/11/2026 | 24/11/2026 | <https://docs.aws.amazon.com/wellarchitected/> |
| 4 | - Hoàn thiện kiến trúc trên 2 Availability Zone, RDS Multi-AZ <br> - Bổ sung CloudFront, WAF, Route 53, IAM, CloudWatch vào sơ đồ <br> - Vẽ sơ đồ kiến trúc chi tiết | 25/11/2026 | 25/11/2026 | <https://docs.aws.amazon.com/vpc/> <br> <https://docs.aws.amazon.com/rds/> |
| 5 | - Lập dự toán chi phí bằng AWS Pricing Calculator cho từng dịch vụ <br> - Lập 2 kịch bản: môi trường dev và môi trường production <br> - So sánh On-Demand với Reserved Instance / Savings Plans | 26/11/2026 | 26/11/2026 | <https://calculator.aws/> |
| 6 | - Theo dõi chi phí thực tế bằng Cost Explorer, đối chiếu với dự toán <br> - Tìm tài nguyên phát sinh chi phí không cần thiết <br> - Thiết lập AWS Budgets và cảnh báo khi vượt ngưỡng | 27/11/2026 | 27/11/2026 | <https://docs.aws.amazon.com/cost-management/> |
| 7 | - Điều chỉnh kiến trúc để giảm chi phí: hạ cấu hình instance dev, dùng lifecycle policy cho S3, giảm thời gian lưu log <br> - Cập nhật lại dự toán sau tối ưu <br> - Đánh giá kiến trúc theo 6 trụ cột Well-Architected | 28/11/2026 | 28/11/2026 | <https://docs.aws.amazon.com/wellarchitected/> |
| CN | - Hoàn thiện sơ đồ kiến trúc cuối cùng, Proposal, Project Summary <br> - Viết báo cáo chi phí (dự toán, thực tế, phương án tối ưu) <br> - Chuẩn bị phần kiến trúc và chi phí trong slide cuối kỳ | 29/11/2026 | 29/11/2026 | - |

### Kết quả đạt được trong tuần 11

* Hoàn thành sơ đồ kiến trúc AWS cuối cùng, có đủ các thành phần mạng, ứng dụng, cơ sở dữ liệu, phân phối nội dung và bảo mật.

* Có bảng dự toán chi phí chi tiết theo từng dịch vụ cho cả môi trường dev và production.

* Thiết lập AWS Budgets với cảnh báo khi chi phí vượt ngưỡng; đối chiếu được chi phí thực tế với dự toán.

* Giảm chi phí hàng tháng nhờ hạ cấu hình instance dev, áp dụng lifecycle policy cho S3 và rút ngắn thời gian lưu log.

* Hoàn thành báo cáo chi phí, Proposal, Project Summary và phần kiến trúc, chi phí trong slide cuối kỳ.

### Khó khăn và bài học kinh nghiệm

* Chi phí thực tế lệch so với dự toán ban đầu do bỏ sót các khoản phụ như NAT Gateway, truyền dữ liệu ra ngoài và lưu log; bài học là cần tính cả các chi phí ẩn khi lập dự toán.
* Việc chọn giữa các phương án triển khai cần cân bằng giữa chi phí, độ phức tạp vận hành và nhu cầu thực tế của dự án.