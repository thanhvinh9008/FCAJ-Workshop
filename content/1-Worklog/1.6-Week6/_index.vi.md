---
title: "Nhật ký công việc Tuần 6"
date: 2026-06-08
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---


### Mục tiêu tuần 6

* Xây dựng tầng lưu trữ dữ liệu của hệ thống.
* Lưu trữ dữ liệu lưu lượng mạng đã xử lý.
* Xây dựng cơ chế ghi nhận quyết định của AI Agent.
* Chuẩn bị dữ liệu cho quá trình phát hiện bất thường.

### Công việc thực hiện

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành |
|------|-----------|--------------|----------------|
| 1 | Thiết kế cấu trúc bảng DynamoDB cho dữ liệu lưu lượng mạng | 08/06/2026 | 08/06/2026 |
| 2 | Tạo bảng DynamoDB lưu trữ thống kê lưu lượng mạng | 09/06/2026 | 09/06/2026 |
| 3 | Tạo bảng DynamoDB lưu trữ Audit Log của AI Agent | 10/06/2026 | 10/06/2026 |
| 4 | Tích hợp Lambda với DynamoDB | 11/06/2026 | 11/06/2026 |
| 5 | Xây dựng chức năng ghi và đọc dữ liệu | 12/06/2026 | 12/06/2026 |
| 6 | Kiểm tra dữ liệu lưu trữ và tính toàn vẹn của Audit Log | 13/06/2026 | 13/06/2026 |

### Kết quả đạt được

* Thiết kế và triển khai thành công các bảng DynamoDB cho hệ thống.

* Tạo các bảng dữ liệu:

  * netmon-app-traffic-stats
  * netmon-app-agent-decisions

* Xây dựng cơ chế lưu trữ tự động dữ liệu lưu lượng mạng đã xử lý.

* Triển khai Audit Log để theo dõi các quyết định của AI Agent.

* Kiểm tra thành công quá trình ghi và đọc dữ liệu từ DynamoDB.

* Hoàn thiện tầng dữ liệu phục vụ phân tích và phát hiện bất thường.

### Tài nguyên AWS đã tạo

* Amazon DynamoDB
* netmon-app-traffic-stats
* netmon-app-agent-decisions
* IAM Policy cho DynamoDB
* Lambda Integration

### Kiến thức và kỹ năng đạt được

* Thiết kế cơ sở dữ liệu NoSQL
* Amazon DynamoDB
* AWS SDK
* Lưu trữ dữ liệu trên Cloud
* Audit Logging
* Quản lý phân quyền IAM

### Kế hoạch tuần tiếp theo

* Triển khai Amazon Bedrock Agent.
* Xây dựng Agent Instructions.
* Thiết lập luồng phân tích bất thường bằng AI.
* Tích hợp AI Agent với dữ liệu giám sát mạng.