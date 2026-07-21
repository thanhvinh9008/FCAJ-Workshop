---
title: "Week 4 Worklog"
date: 2026-05-25
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---


### Week 4 Objectives

* Enable network traffic logging within AWS.
* Configure centralized log storage.
* Validate traffic collection from the monitoring environment.
* Prepare data sources for automated processing.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date |
|------|------|------------|----------------|
| 1 | Create Amazon S3 bucket for network log storage | 25/05/2026 | 25/05/2026 |
| 2 | Configure bucket policies and access permissions | 26/05/2026 | 26/05/2026 |
| 3 | Enable VPC Flow Logs for project VPC | 27/05/2026 | 27/05/2026 |
| 4 | Configure log delivery from VPC Flow Logs to Amazon S3 | 28/05/2026 | 28/05/2026 |
| 5 | Generate test traffic and verify log collection | 29/05/2026 | 29/05/2026 |
| 6 | Validate log structure and prepare for processing pipeline | 30/05/2026 | 30/05/2026 |

### Week 4 Achievements

* Successfully created a centralized Amazon S3 bucket for storing network logs.

* Enabled VPC Flow Logs for monitoring network activity within the project VPC.

* Configured automatic log delivery from VPC Flow Logs to Amazon S3.

* Verified successful collection of network traffic records.

* Generated test traffic and confirmed log entries were stored correctly.

* Prepared the data ingestion layer for downstream processing.

### AWS Resources Created

* Amazon S3 Bucket
* VPC Flow Logs
* IAM Roles and Permissions
* Log Delivery Configuration

### Knowledge and Skills Gained

* AWS Logging and Monitoring
* Amazon S3 Storage Management
* VPC Flow Logs Configuration
* Network Traffic Analysis
* AWS IAM Permissions
* Data Collection Architecture

### Next Week Plan

* Develop Lambda preprocessing function.
* Parse VPC Flow Logs records.
* Transform and normalize traffic data.
* Prepare data for DynamoDB storage.