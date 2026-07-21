---
title: "Week 5 Worklog"
date: 2026-06-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---


### Week 5 Objectives

* Build a serverless data processing pipeline.
* Parse and normalize VPC Flow Logs data.
* Filter unnecessary records and extract relevant network information.
* Prepare structured data for DynamoDB storage.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date |
|------|------|------------|----------------|
| 1 | Design the log processing workflow | 01/06/2026 | 01/06/2026 |
| 2 | Create Lambda function for preprocessing VPC Flow Logs | 02/06/2026 | 02/06/2026 |
| 3 | Implement log parsing and field extraction logic | 03/06/2026 | 03/06/2026 |
| 4 | Filter invalid and duplicate records | 04/06/2026 | 04/06/2026 |
| 5 | Transform network traffic data into structured format | 05/06/2026 | 05/06/2026 |
| 6 | Test and validate processed data output | 06/06/2026 | 06/06/2026 |

### Week 5 Achievements

* Successfully developed a Lambda-based preprocessing pipeline.

* Implemented automated parsing of VPC Flow Logs records.

* Extracted key traffic information:

  * Source IP
  * Destination IP
  * Protocol
  * Port
  * Action (ACCEPT/REJECT)
  * Packet Count
  * Byte Count

* Implemented filtering logic to remove invalid records.

* Standardized log format for downstream processing.

* Validated data accuracy using generated test traffic.

### AWS Resources Created

* AWS Lambda (Preprocessing Function)
* IAM Execution Role
* Event Trigger Configuration
* CloudWatch Logs

### Knowledge and Skills Gained

* AWS Lambda Development
* Event-Driven Processing
* Log Parsing Techniques
* CloudWatch Monitoring
* Data Transformation and Normalization
* Serverless Architecture Design

### Next Week Plan

* Create DynamoDB tables.
* Store processed traffic statistics.
* Build audit logging mechanism.
* Prepare data layer for AI analysis.