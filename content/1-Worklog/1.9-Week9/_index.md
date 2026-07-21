---
title: "Week 9 Worklog"
date: 2026-06-29
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---


### Week 9 Objectives

* Improve anomaly detection accuracy.
* Implement risk escalation mechanisms.
* Detect distributed attacks from multiple sources.
* Validate the system using attack simulation tools.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date |
|------|------|------------|----------------|
| 1 | Enhance anomaly detection logic in the checkTrafficAnomaly Lambda function | 29/06/2026 | 29/06/2026 |
| 2 | Implement risk escalation logic (MEDIUM → HIGH) | 30/06/2026 | 30/06/2026 |
| 3 | Develop multi-source attack detection mechanisms | 01/07/2026 | 01/07/2026 |
| 4 | Prepare attack simulation environment using Nmap | 02/07/2026 | 02/07/2026 |
| 5 | Conduct testing with hping3 and various port scanning techniques | 03/07/2026 | 03/07/2026 |
| 6 | Analyze detection results and optimize system accuracy | 04/07/2026 | 04/07/2026 |

### Week 9 Achievements

* Enhanced the checkTrafficAnomaly Lambda function to identify abnormal traffic patterns more effectively.

* Successfully implemented an escalation mechanism:

  * MEDIUM → HIGH severity escalation
  * Automatic severity increase when suspicious activities are repeatedly detected from the same source IP within a short period.

* Developed detection logic for attacks originating from multiple IP sources.

* Improved AI-generated recommendations based on detected threat severity.

* Successfully performed attack simulations using:

  * Nmap
  * hping3
  * Port Scanning
  * Traffic Flood Simulation

* Verified that detected anomalies were properly recorded in the audit logging system.

### AWS Resources Utilized

* AWS Lambda (checkTrafficAnomaly)
* Amazon DynamoDB (netmon-app-traffic-stats)
* Amazon DynamoDB (netmon-app-agent-decisions)
* Amazon Bedrock Agent
* Amazon CloudWatch Logs

### Knowledge and Skills Gained

* Network Traffic Analysis
* Threat Detection Techniques
* Risk Escalation Design
* Security Event Correlation
* AI-Based Threat Analysis
* Attack Simulation and Validation

### Next Week Plan

* Develop CloudWatch Dashboard.
* Visualize anomaly detection statistics.
* Display alert and audit log metrics.
* Prepare monitoring dashboards for project demonstration.