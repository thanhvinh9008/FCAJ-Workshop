---
title: "Nhật ký công việc Tuần 4"
date: 2026-05-25
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---


### Mục tiêu tuần 4

* Kích hoạt cơ chế ghi nhận lưu lượng mạng trên AWS.
* Xây dựng kho lưu trữ tập trung cho dữ liệu log.
* Kiểm tra khả năng thu thập dữ liệu từ môi trường giám sát.
* Chuẩn bị nguồn dữ liệu cho các bước xử lý tự động.

### Công việc thực hiện

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành |
|------|-----------|--------------|----------------|
| 1 | Tạo Amazon S3 Bucket lưu trữ log mạng | 25/05/2026 | 25/05/2026 |
| 2 | Cấu hình quyền truy cập và chính sách Bucket | 26/05/2026 | 26/05/2026 |
| 3 | Kích hoạt VPC Flow Logs cho VPC của dự án | 27/05/2026 | 27/05/2026 |
| 4 | Cấu hình ghi log từ VPC Flow Logs về Amazon S3 | 28/05/2026 | 28/05/2026 |
| 5 | Tạo lưu lượng thử nghiệm và xác thực việc thu thập log | 29/05/2026 | 29/05/2026 |
| 6 | Kiểm tra cấu trúc dữ liệu log và chuẩn bị cho bước xử lý tiếp theo | 30/05/2026 | 30/05/2026 |

### Kết quả đạt được

* Tạo thành công Amazon S3 Bucket phục vụ lưu trữ log mạng tập trung.

* Kích hoạt VPC Flow Logs để giám sát hoạt động mạng trong hệ thống.

* Thiết lập cơ chế tự động chuyển log từ VPC Flow Logs sang Amazon S3.

* Kiểm tra và xác nhận việc thu thập dữ liệu mạng thành công.

* Tạo lưu lượng kiểm thử và xác thực dữ liệu được ghi nhận chính xác.

* Hoàn thiện tầng thu thập dữ liệu phục vụ xử lý ở các giai đoạn tiếp theo.

### Tài nguyên AWS đã tạo

* Amazon S3 Bucket
* VPC Flow Logs
* IAM Role
* Cấu hình chuyển log

### Kiến thức và kỹ năng đạt được

* Quản lý lưu trữ Amazon S3
* Cấu hình VPC Flow Logs
* Thu thập dữ liệu mạng trên AWS
* Quản lý IAM và phân quyền
* Phân tích log mạng
* Thiết kế Data Ingestion Layer

### Kế hoạch tuần tiếp theo

* Phát triển Lambda tiền xử lý dữ liệu.
* Phân tích và chuẩn hóa dữ liệu VPC Flow Logs.
* Chuẩn bị dữ liệu cho DynamoDB.
* Xây dựng Data Processing Pipeline.