---
title: "Week 11 Worklog"
date: 2026-07-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---


### Week 11 Objectives

* Improve system security and reliability.
* Apply least-privilege IAM policies.
* Implement failure handling mechanisms.
* Validate the complete monitoring workflow.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date |
|------|------|------------|----------------|
| 1 | Review IAM permissions and remove excessive privileges | 13/07/2026 | 13/07/2026 |
| 2 | Create custom least-privilege IAM policies | 14/07/2026 | 14/07/2026 |
| 3 | Configure Dead Letter Queue (DLQ) for Lambda functions | 15/07/2026 | 15/07/2026 |
| 4 | Create VPC Gateway Endpoints for S3 and DynamoDB | 16/07/2026 | 16/07/2026 |
| 5 | Validate fault-tolerance and recovery mechanisms | 17/07/2026 | 17/07/2026 |
| 6 | Perform end-to-end system testing | 18/07/2026 | 18/07/2026 |

### Week 11 Achievements

* Replaced broad AWS managed policies with custom least-privilege IAM policies.

* Improved security posture by limiting access only to required AWS resources.

* Configured Amazon SQS Dead Letter Queue (DLQ) for critical Lambda functions.

* Improved fault tolerance and error recovery capabilities.

* Created VPC Gateway Endpoints for:

  * Amazon S3
  * Amazon DynamoDB

* Reduced dependency on public network routing for AWS service access.

* Successfully validated the complete monitoring workflow from traffic collection to alert delivery.

### AWS Resources Created

* Custom IAM Policies
* Amazon SQS Dead Letter Queue
* Lambda Failure Handling Configuration
* VPC Gateway Endpoint (S3)
* VPC Gateway Endpoint (DynamoDB)

### Knowledge and Skills Gained

* IAM Least Privilege Design
* AWS Security Best Practices
* Dead Letter Queue Architecture
* Fault Tolerance Design
* VPC Endpoint Configuration
* End-to-End System Validation

### Next Week Plan

* Final project testing.
* Performance evaluation.
* Documentation completion.
* Project presentation and demonstration.