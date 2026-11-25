---
title: "Worklog Tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

* Vẽ thiết kế tổng quan (HLD) và thiết kế chi tiết (LLD) theo Well-Architected Framework.
* Ước tính tổng chi phí sở hữu (TCO).
* Xây dựng nền tảng mạng: VPC, subnet và bảo mật cơ bản.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Thu thập yêu cầu và vẽ sơ đồ luồng dữ liệu | 16/11/2026 | 16/11/2026 | - |
| 3 | - Ước tính chi phí bằng AWS Pricing Calculator <br> - Đối chiếu thiết kế với 5 trụ cột Well-Architected | 17/11/2026 | 17/11/2026 | <https://calculator.aws/> |
| 4 | - Viết IaC (Terraform/CloudFormation) cho VPC, subnet, NAT Gateway và route table | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/cloudformation/> |
| 5 | - Tạo Security Group cho các tầng bastion, ứng dụng và cơ sở dữ liệu | 19/11/2026 | 19/11/2026 | - |
| 6 | - Rà soát cấu hình mạng và cập nhật tài liệu kiến trúc | 20/11/2026 | 20/11/2026 | - |

### Kết quả đạt được trong tuần 10

* Hoàn thiện kiến trúc: thiết kế single-AZ cho đơn giản, RDS MySQL bật Multi-AZ và S3 để lưu file tĩnh và bản sao lưu.

* Ước tính chi phí ban đầu, dùng Spot Instance cho môi trường dev và Savings Plans cho prod.

* Dựng VPC với public subnet và private subnet bằng IaC.

* Áp dụng nguyên tắc least privilege cho Security Group của từng tầng.
