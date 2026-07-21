---
title: "Nhật ký công việc Tuần 9"
date: 2026-06-29
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---


### Mục tiêu tuần 9

* Hoàn thiện thuật toán phát hiện bất thường.
* Triển khai cơ chế Escalation mức độ rủi ro.
* Phát hiện các cuộc tấn công từ nhiều nguồn.
* Kiểm thử hệ thống bằng các công cụ mô phỏng tấn công.

### Công việc thực hiện

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành |
|------|-----------|--------------|----------------|
| 1 | Nâng cấp logic phát hiện bất thường trong Lambda checkTrafficAnomaly | 29/06/2026 | 29/06/2026 |
| 2 | Triển khai cơ chế Escalation (MEDIUM → HIGH) | 30/06/2026 | 30/06/2026 |
| 3 | Xây dựng cơ chế phát hiện tấn công từ nhiều nguồn IP | 01/07/2026 | 01/07/2026 |
| 4 | Tạo môi trường mô phỏng tấn công bằng nmap | 02/07/2026 | 02/07/2026 |
| 5 | Kiểm thử bằng hping3 và các dạng quét cổng khác nhau | 03/07/2026 | 03/07/2026 |
| 6 | Đánh giá kết quả phát hiện và tối ưu độ chính xác | 04/07/2026 | 04/07/2026 |

### Kết quả đạt được

* Hoàn thiện Lambda checkTrafficAnomaly với khả năng phát hiện các mẫu lưu lượng bất thường.

* Triển khai thành công cơ chế Escalation:

  * MEDIUM → HIGH
  * Tự động tăng mức độ nghiêm trọng khi cùng một IP xuất hiện nhiều lần trong khoảng thời gian ngắn.

* Xây dựng cơ chế phát hiện quét mạng từ nhiều nguồn IP đồng thời.

* Hoàn thiện cơ chế đề xuất hành động xử lý dựa trên mức độ rủi ro.

* Thực hiện thành công các kịch bản kiểm thử bằng:

  * nmap
  * hping3
  * Port Scanning
  * Traffic Flood Simulation

* Xác nhận hệ thống có khả năng phát hiện và ghi nhận các sự kiện bất thường vào Audit Log.

### Tài nguyên AWS sử dụng

* Lambda (checkTrafficAnomaly)
* DynamoDB (netmon-app-traffic-stats)
* DynamoDB (netmon-app-agent-decisions)
* Amazon Bedrock Agent
* CloudWatch Logs

### Kiến thức và kỹ năng đạt được

* Network Traffic Analysis
* Attack Pattern Detection
* Escalation Logic Design
* Security Event Correlation
* AI-Based Threat Detection
* Attack Simulation Techniques

### Kế hoạch tuần tiếp theo

* Xây dựng CloudWatch Dashboard.
* Hiển thị số lượng bất thường theo thời gian.
* Hiển thị thống kê cảnh báo và Audit Log.
* Chuẩn bị giao diện trực quan phục vụ demo hệ thống.