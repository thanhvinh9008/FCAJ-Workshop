---
title: "Nhật ký công việc Tuần 5"
date: 2026-06-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---


### Mục tiêu tuần 5

* Xây dựng quy trình xử lý dữ liệu theo mô hình serverless.
* Phân tích và chuẩn hóa dữ liệu từ VPC Flow Logs.
* Loại bỏ dữ liệu không hợp lệ.
* Chuẩn bị dữ liệu cho DynamoDB và AI Agent.

### Công việc thực hiện

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành |
|------|-----------|--------------|----------------|
| 1 | Thiết kế luồng xử lý dữ liệu log mạng | 01/06/2026 | 01/06/2026 |
| 2 | Tạo Lambda tiền xử lý dữ liệu VPC Flow Logs | 02/06/2026 | 02/06/2026 |
| 3 | Xây dựng chức năng phân tích và trích xuất trường dữ liệu | 03/06/2026 | 03/06/2026 |
| 4 | Lọc dữ liệu lỗi và dữ liệu trùng lặp | 04/06/2026 | 04/06/2026 |
| 5 | Chuẩn hóa dữ liệu lưu lượng mạng | 05/06/2026 | 05/06/2026 |
| 6 | Kiểm thử và xác thực dữ liệu đầu ra | 06/06/2026 | 06/06/2026 |

### Kết quả đạt được

* Xây dựng thành công Lambda tiền xử lý dữ liệu.

* Tự động phân tích các bản ghi từ VPC Flow Logs.

* Trích xuất các trường dữ liệu quan trọng:

  * Địa chỉ IP nguồn
  * Địa chỉ IP đích
  * Giao thức mạng
  * Cổng kết nối
  * Trạng thái ACCEPT/REJECT
  * Số lượng gói tin
  * Lưu lượng dữ liệu

* Loại bỏ dữ liệu không hợp lệ.

* Chuẩn hóa dữ liệu phục vụ các bước xử lý tiếp theo.

* Kiểm tra thành công dữ liệu bằng lưu lượng mạng thử nghiệm.

### Tài nguyên AWS đã tạo

* AWS Lambda xử lý dữ liệu
* IAM Role
* Event Trigger
* CloudWatch Logs

### Kiến thức và kỹ năng đạt được

* Phát triển AWS Lambda
* Xử lý dữ liệu theo sự kiện
* Phân tích log mạng
* Giám sát bằng CloudWatch
* Chuẩn hóa dữ liệu
* Thiết kế kiến trúc Serverless

### Kế hoạch tuần tiếp theo

* Tạo bảng DynamoDB.
* Lưu trữ dữ liệu lưu lượng mạng.
* Xây dựng cơ chế Audit Log.
* Chuẩn bị dữ liệu cho Amazon Bedrock Agent.