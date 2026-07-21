---
title: "Nhật ký công việc Tuần 2"
date: 2026-05-11
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---


### Mục tiêu tuần 2

* Thiết kế và triển khai hạ tầng mạng trên AWS.
* Cấu hình kết nối giữa các tài nguyên trong hệ thống.
* Chuẩn bị môi trường cho việc thu thập và giám sát lưu lượng mạng.

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành |link tham khảo |
|------|------------|------------|----------------|------------|
| 1 | Thiết kế kiến trúc VPC và sơ đồ địa chỉ IP | 11/05/2026 | 11/05/2026 | |
| 2 | Tạo VPC và cấu hình dải địa chỉ CIDR | 12/05/2026 | 12/05/2026 | |
| 3 | Tạo Public Subnet và cấu hình Route Table | 13/05/2026 | 13/05/2026 | |
| 4 | Triển khai Internet Gateway và liên kết với VPC | 14/05/2026 | 14/05/2026 | |
| 5 | Cấu hình Security Group và các quy tắc truy cập mạng | 15/05/2026 | 15/05/2026 | |
| 6 | Kiểm tra kết nối mạng và xác thực hạ tầng đã triển khai | 16/05/2026 | 16/05/2026 | |

### Kết quả đạt được

* Hoàn thành thiết kế kiến trúc mạng cho hệ thống.

* Tạo và cấu hình thành công:

  * Amazon VPC
  * Public Subnet
  * Route Table
  * Internet Gateway
  * Security Group

* Thiết lập định tuyến mạng phục vụ truy cập Internet.

* Cấu hình chính sách kiểm soát lưu lượng vào và ra hệ thống.

* Kiểm tra và xác nhận kết nối giữa các tài nguyên AWS.

* Hoàn thiện nền tảng hạ tầng mạng để triển khai EC2 và hệ thống giám sát ở các tuần tiếp theo.

### Tài nguyên AWS đã tạo

* netmon-infra-vpc
* netmon-infra-subnet-public
* Internet Gateway
* Route Table
* Security Group

### Kiến thức và kỹ năng đạt được

* Kiến thức mạng trong AWS
* Thiết kế Amazon VPC
* Quy hoạch CIDR
* Cấu hình Route Table
* Tích hợp Internet Gateway
* Quản lý Security Group
* Thực hành bảo mật mạng trên AWS

### Kế hoạch tuần tiếp theo

* Triển khai EC2.
* Cấu hình SSH.
* Cài đặt Honeypot.
* Tạo lưu lượng kiểm thử cho hệ thống giám sát.