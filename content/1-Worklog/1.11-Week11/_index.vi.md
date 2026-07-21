---
title: "Nhật ký công việc Tuần 11"
date: 2026-07-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---


### Mục tiêu tuần 11

* Nâng cao tính bảo mật của hệ thống.
* Áp dụng nguyên tắc Least Privilege.
* Triển khai cơ chế xử lý lỗi.
* Kiểm thử toàn bộ luồng hoạt động.

### Công việc thực hiện

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành |
|------|-----------|--------------|----------------|
| 1 | Rà soát và tối ưu quyền IAM | 13/07/2026 | 13/07/2026 |
| 2 | Tạo Custom IAM Policy theo nguyên tắc Least Privilege | 14/07/2026 | 14/07/2026 |
| 3 | Triển khai Dead Letter Queue (DLQ) cho Lambda | 15/07/2026 | 15/07/2026 |
| 4 | Tạo VPC Gateway Endpoint cho S3 và DynamoDB | 16/07/2026 | 16/07/2026 |
| 5 | Kiểm tra khả năng xử lý lỗi và phục hồi | 17/07/2026 | 17/07/2026 |
| 6 | Kiểm thử End-to-End toàn hệ thống | 18/07/2026 | 18/07/2026 |

### Kết quả đạt được

* Thay thế các AWS Managed Policies bằng Custom Policies phù hợp hơn với yêu cầu thực tế.

* Áp dụng thành công nguyên tắc Least Privilege nhằm giảm thiểu rủi ro bảo mật.

* Triển khai Amazon SQS Dead Letter Queue cho các Lambda quan trọng:

  * checkTrafficAnomaly
  * netmon-tool-sendAlert
  * netmon-tool-blockIP

* Tăng khả năng chịu lỗi và theo dõi lỗi của hệ thống.

* Tạo thành công VPC Gateway Endpoint cho:

  * Amazon S3
  * Amazon DynamoDB

* Tối ưu luồng truy cập dịch vụ AWS trong VPC.

* Kiểm thử thành công toàn bộ quy trình:

  * Thu thập Flow Logs
  * Tiền xử lý dữ liệu
  * Phân tích bằng AI Agent
  * Ghi Audit Log
  * Gửi cảnh báo SNS
  * Hiển thị Dashboard

### Tài nguyên AWS đã tạo

* Custom IAM Policies
* Amazon SQS DLQ
* Lambda Failure Handling
* VPC Endpoint (S3)
* VPC Endpoint (DynamoDB)

### Kiến thức và kỹ năng đạt được

* IAM Security Best Practices
* Least Privilege Access Control
* Dead Letter Queue
* Fault Tolerance
* VPC Endpoint
* End-to-End Testing

### Kế hoạch tuần tiếp theo

* Hoàn thiện tài liệu dự án.
* Đánh giá hiệu năng hệ thống.
* Chuẩn bị slide báo cáo.
* Thực hiện demo và nghiệm thu dự án.