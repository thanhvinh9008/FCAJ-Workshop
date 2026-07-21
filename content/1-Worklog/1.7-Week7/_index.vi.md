---
title: "Nhật ký công việc Tuần 7"
date: 2026-06-15
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---


### Mục tiêu tuần 7

* Triển khai Amazon Bedrock Agent.
* Xây dựng hướng dẫn hoạt động (Agent Instructions).
* Kết nối dữ liệu mạng với AI Agent.
* Tự động phát hiện bất thường trong lưu lượng mạng.

### Công việc thực hiện

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành |
|------|-----------|--------------|----------------|
| 1 | Nghiên cứu kiến trúc và khả năng của Amazon Bedrock Agent | 15/06/2026 | 15/06/2026 |
| 2 | Tạo Bedrock Agent cho hệ thống giám sát mạng | 16/06/2026 | 16/06/2026 |
| 3 | Cấu hình Agent Instructions và luồng phân tích bảo mật | 17/06/2026 | 17/06/2026 |
| 4 | Xây dựng Lambda Tools cho Agent | 18/06/2026 | 18/06/2026 |
| 5 | Kết nối dữ liệu DynamoDB với Bedrock Agent | 19/06/2026 | 19/06/2026 |
| 6 | Kiểm thử khả năng phát hiện bất thường và đề xuất xử lý | 20/06/2026 | 20/06/2026 |

### Kết quả đạt được

* Triển khai thành công Amazon Bedrock Agent cho hệ thống.

* Cấu hình Agent có khả năng:

  * Phân tích lưu lượng mạng
  * Đánh giá mức độ rủi ro
  * Phát hiện hành vi bất thường
  * Đề xuất biện pháp xử lý

* Xây dựng và tích hợp các Lambda Tool:

  * getNetworkMetrics
  * checkTrafficAnomaly
  * sendAlert

* Kết nối thành công Agent với dữ liệu lưu lượng mạng trong DynamoDB.

* Thực hiện phân tích bất thường bằng AI dựa trên dữ liệu thực tế.

* Sinh khuyến nghị bảo mật tự động từ Agent.

### Tài nguyên AWS đã tạo

* Amazon Bedrock Agent
* Agent Alias
* Lambda Tools
* IAM Role
* Permission Policies

### Kiến thức và kỹ năng đạt được

* Amazon Bedrock Agent
* Generative AI trên AWS
* Agent-Based AI Architecture
* Tích hợp Lambda với AI Agent
* Phân tích bảo mật bằng AI
* Tự động hóa quyết định bằng AI

### Kế hoạch tuần tiếp theo

* Tích hợp Amazon SNS.
* Xây dựng hệ thống cảnh báo tự động.
* Hoàn thiện Audit Logging.
* Kiểm thử luồng AI End-to-End.