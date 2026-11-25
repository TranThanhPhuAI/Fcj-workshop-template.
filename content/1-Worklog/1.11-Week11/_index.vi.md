---
title: "Worklog Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

* Triển khai các tài nguyên compute và cơ sở dữ liệu chính.
* Thiết lập pipeline CI/CD.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Tạo cơ sở dữ liệu RDS (Single-AZ trước) | 23/11/2026 | 23/11/2026 | <https://docs.aws.amazon.com/rds/> |
| 3 | - Chuyển RDS sang Multi-AZ <br> - Kết nối ứng dụng với MySQL và kiểm tra | 24/11/2026 | 24/11/2026 | <https://docs.aws.amazon.com/rds/> |
| 4 | - Thiết lập repository mã nguồn (GitHub) và AWS CodeBuild | 25/11/2026 | 25/11/2026 | <https://docs.aws.amazon.com/codebuild/> |
| 5 | - Thiết lập AWS CodeDeploy và AWS CodePipeline để triển khai lên EC2 | 26/11/2026 | 26/11/2026 | <https://docs.aws.amazon.com/codepipeline/> |
| 6 | - Kiểm tra toàn bộ pipeline từ đầu đến cuối | 27/11/2026 | 27/11/2026 | - |

### Kết quả đạt được trong tuần 11

* RDS chạy ở chế độ Multi-AZ và các máy chủ ứng dụng đã kết nối được với cơ sở dữ liệu.

* Xây dựng pipeline CI/CD tự động: mỗi commit sẽ kích hoạt build và ứng dụng được triển khai lên EC2 theo kiểu rolling, không gián đoạn.
