---
title: "Nhật ký công việc Tuần 3"
date: 2026-05-18
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---


### Mục tiêu tuần 3

* Triển khai EC2 phục vụ giám sát và thu thập dữ liệu mạng.
* Cấu hình truy cập từ xa an toàn.
* Chuẩn bị môi trường Honeypot phục vụ mô phỏng tấn công.
* Kiểm tra khả năng kết nối trong hạ tầng AWS.

### Công việc thực hiện

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành |
|------|-----------|--------------|----------------|
| 1 | Tạo EC2 trong VPC của dự án | 18/05/2026 | 18/05/2026 |
| 2 | Cấu hình Security Group và các quy tắc truy cập | 19/05/2026 | 19/05/2026 |
| 3 | Thiết lập SSH và quản lý Key Pair | 20/05/2026 | 20/05/2026 |
| 4 | Gán và kiểm tra Public IP | 21/05/2026 | 21/05/2026 |
| 5 | Triển khai môi trường giám sát và Honeypot | 22/05/2026 | 22/05/2026 |
| 6 | Tạo lưu lượng mạng thử nghiệm để kiểm tra hệ thống | 23/05/2026 | 23/05/2026 |

### Kết quả đạt được

* Triển khai thành công EC2 phục vụ giám sát hệ thống.

* Cấu hình EC2 hoạt động trong hạ tầng VPC của dự án.

* Thiết lập SSH an toàn bằng AWS Key Pair.

* Cấu hình Security Group cho phép các kết nối cần thiết.

* Kiểm tra thành công khả năng truy cập Internet và kết nối từ bên ngoài.

* Chuẩn bị môi trường Honeypot phục vụ thu thập lưu lượng đáng ngờ.

* Tạo và xác thực lưu lượng thử nghiệm phục vụ các bước giám sát tiếp theo.

### Tài nguyên AWS đã tạo

* EC2 Monitoring Instance
* Key Pair
* Security Group
* Public IP

### Kiến thức và kỹ năng đạt được

* Triển khai Amazon EC2
* Quản trị máy chủ Linux
* Quản lý SSH và Key Pair
* Cấu hình Security Group
* Mô phỏng lưu lượng mạng
* Giám sát hệ thống mạng

### Kế hoạch tuần tiếp theo

* Kích hoạt VPC Flow Logs.
* Tạo Amazon S3 Bucket lưu trữ log.
* Kiểm tra quá trình thu thập log.
* Chuẩn bị Data Pipeline cho hệ thống AI.