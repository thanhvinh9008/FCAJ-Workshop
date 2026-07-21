---
title: "Nhật ký công việc Tuần 7"
date: 2026-06-15
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---


### Mục tiêu tuần 8

* Xây dựng hệ thống cảnh báo bảo mật tự động.
* Tích hợp Amazon SNS gửi thông báo.
* Hoàn thiện cơ chế Audit Log.
* Triển khai luồng phản hồi tự động của hệ thống.

### Công việc thực hiện

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành |
|------|-----------|--------------|----------------|
| 1 | Tạo SNS Topic cho cảnh báo bảo mật | 22/06/2026 | 22/06/2026 |
| 2 | Cấu hình Email Subscription và kiểm thử | 23/06/2026 | 23/06/2026 |
| 3 | Xây dựng Lambda sendAlert | 24/06/2026 | 24/06/2026 |
| 4 | Ghi quyết định của AI Agent vào DynamoDB Audit Log | 25/06/2026 | 25/06/2026 |
| 5 | Triển khai cơ chế chống cảnh báo trùng lặp | 26/06/2026 | 26/06/2026 |
| 6 | Kiểm thử toàn bộ luồng phát hiện bất thường và gửi cảnh báo | 27/06/2026 | 27/06/2026 |

### Kết quả đạt được

* Tạo và cấu hình thành công Amazon SNS cho hệ thống cảnh báo.

* Thiết lập gửi email cảnh báo tự động khi phát hiện bất thường.

* Xây dựng Lambda sendAlert để gửi thông báo từ AI Agent.

* Lưu trữ lịch sử quyết định của Agent trong DynamoDB.

* Hoàn thiện cơ chế chống gửi cảnh báo trùng lặp.

* Kiểm thử thành công toàn bộ luồng:

  * Phát hiện bất thường
  * Sinh quyết định AI
  * Ghi Audit Log
  * Gửi Email cảnh báo

### Tài nguyên AWS đã tạo

* SNS Topic (netmon-app-alerts)
* Email Subscription
* Lambda sendAlert
* DynamoDB Audit Log
* IAM Policy

### Kiến thức và kỹ năng đạt được

* Amazon SNS
* Hệ thống cảnh báo tự động
* Audit Logging
* Event-Driven Architecture
* Tích hợp Lambda
* Quản lý phản hồi sự cố

### Kế hoạch tuần tiếp theo

* Hoàn thiện cơ chế Escalation.
* Triển khai phát hiện tấn công từ nhiều nguồn.
* Thử nghiệm mô phỏng tấn công thực tế bằng nmap và hping3.
* Tối ưu độ chính xác của AI Agent.