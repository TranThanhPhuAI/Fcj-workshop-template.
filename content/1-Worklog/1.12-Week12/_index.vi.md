---
title: "Worklog Tuần 12"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12

* Thiết lập dashboard giám sát và kiểm tra bảo mật.
* Hoàn thiện tài liệu, các tối ưu và slide thuyết trình.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Tạo CloudWatch alarm và dashboard giám sát <br> - Rà soát bảo mật bằng Trusted Advisor và GuardDuty <br> - Xóa các tài nguyên không dùng để giảm chi phí <br> - Viết runbook và hướng dẫn triển khai lại <br> - Chuẩn bị slide cuối kỳ: kiến trúc, khó khăn và bài học rút ra | 30/11/2026 | 30/11/2026 | <https://docs.aws.amazon.com/cloudwatch/> <br> <https://docs.aws.amazon.com/guardduty/> |

### Kết quả đạt được trong tuần 12

* Xây dựng dashboard CloudWatch (CPU, request, kết nối DB, lỗi 4xx/5xx) kèm cảnh báo qua email bằng SNS.

* Thêm rule WAF chống SQL injection và XSS, rà soát lại các IAM role.

* Giảm instance môi trường dev từ t3.medium xuống t3.micro sau 2 tuần chạy thử.

* Hoàn thiện bộ tài liệu: sơ đồ kiến trúc, hướng dẫn triển khai lại và báo cáo chi phí.

* Rút ra bài học về cold start và cấu hình health check.
