---
title: "Proposal"
date: 2026-05-05
weight: 2
chapter: false
pre: " <b> 2. </b> "
---


# AI Agent-based Network Security Monitoring System on AWS
## An Autonomous Serverless Solution for Real-Time Network Threat Detection and Response

### 1. Executive Summary
The Network Security Monitoring Platform is an autonomous threat detection and response system built entirely on AWS Serverless services. It captures network traffic via VPC Flow Logs, uses Amazon Bedrock Agent to reason over the data, and automatically classifies severity, deduplicates alerts, escalates repeated attacks, and executes defensive actions (email alerts, IP blocking via Network ACL). The system reduces manual SOC (Security Operations Center) workload and shortens detection-to-response time from hours to seconds.

### 2. Problem Statement
### What's the Problem?
Traditional network monitoring relies on human analysts to review logs, correlate events, and manually decide on a response. This does not scale, is prone to alert fatigue, and results in delayed reaction to active threats such as port scanning or brute-force attempts.

### The Solution
The platform uses VPC Flow Logs to capture ACCEPT/REJECT traffic, Amazon S3 as the raw log data lake, AWS Lambda for event-driven preprocessing, and Amazon DynamoDB to store traffic statistics and audit trails. An Amazon Bedrock Agent (Amazon Nova Pro) autonomously orchestrates four Action Group tools to analyze traffic, detect anomalies (with whitelist, deduplication, and escalation logic), send alerts via Amazon SNS, and block malicious IPs through Network ACL. Amazon Bedrock Guardrails protects the Agent against prompt-injection attempts.

### Benefits and Return on Investment
The solution removes the need for constant manual log review, cuts detection-to-alert time to near real-time, and creates a reusable reference architecture for AI-driven security automation. Being fully serverless, the platform incurs cost only when actively processing events, keeping monthly operating cost low while remaining scalable if traffic volume grows.

### 3. Solution Architecture
The platform runs in a dedicated VPC (`netmon-infra-vpc`, 10.0.0.0/16) containing a Public Subnet with a single EC2 instance acting as the monitored target. All data processing components (Lambda, DynamoDB, Bedrock Agent, SNS, SQS) are intentionally **not VPC-attached**, since they only interact with managed AWS services via the AWS Public API and IAM — avoiding unnecessary NAT Gateway cost and cold-start latency.

![NetMon Architecture Overview](/images/2-Proposal/netmon_architecture.png)

### AWS Services Used
- **Amazon VPC / EC2**: Hosts the monitored target instance inside a Public Subnet with restricted Security Group rules.
- **VPC Flow Logs**: Captures ACCEPT + REJECT traffic at 1-minute aggregation.
- **Amazon S3**: Stores raw Flow Logs as the ingestion data lake (SSE-KMS encrypted).
- **AWS Lambda**: 5 functions — `preprocess-logs`, `getNetworkMetrics`, `checkTrafficAnomaly`, `sendAlert`, `blockIP`.
- **Amazon DynamoDB**: `traffic-stats` (network metrics) and `agent-decisions` (audit trail) tables, KMS-encrypted with Point-in-Time Recovery enabled.
- **Amazon Bedrock Agent**: Central AI orchestrator (Amazon Nova Pro model) reasoning over 4 Action Group tools.
- **Amazon Bedrock Guardrails**: Blocks prompt-injection and system-prompt exploitation attempts.
- **Amazon SNS**: Delivers email alerts to the security team.
- **Amazon SQS**: Dead Letter Queue for failed asynchronous Lambda events.
- **Amazon CloudWatch**: Dashboard (8 widgets) for logs, metrics, and operational visibility.
- **AWS IAM**: Least-privilege roles scoped per Lambda function.
- **AWS Shield Standard**: Baseline DDoS protection (automatic, no configuration required).

### Component Design
- **Target Instance**: EC2 in the Public Subnet intentionally exposed to capture real attack traffic for detection testing.
- **Data Ingestion**: VPC Flow Logs → S3 → S3 Event Notification triggers `preprocess-logs` Lambda.
- **Data Storage**: DynamoDB stores per-IP traffic statistics and every Agent decision as an immutable audit trail.
- **AI Reasoning**: Bedrock Agent autonomously calls `getNetworkMetrics` and `checkTrafficAnomaly`, then decides whether to call `sendAlert` and/or `blockIP` based on severity.
- **Response Layer**: `sendAlert` publishes to SNS; `blockIP` writes a Network ACL entry when `REAL_BLOCK_ENABLED=true` (defaults to safe logged-only mode).
- **Observability**: CloudWatch Dashboard visualizes anomaly trends, severity classification, alert history, and IP-blocking history.

### 4. Technical Implementation
**Implementation Phases**
- Phase 1 — Network & Ingestion: Design VPC, deploy target EC2, configure VPC Flow Logs and S3 data lake.
- Phase 2 — Data Pipeline: Build `preprocess-logs` Lambda, design DynamoDB schema, validate end-to-end ingestion.
- Phase 3 — AI Agent: Research Bedrock Agent, design and implement all 4 Action Group Lambdas, connect to the Agent.
- Phase 4 — Hardening & Reporting: Apply AWS Well-Architected review, enforce least-privilege IAM, add DLQ, enable KMS encryption and PITR, finalize documentation.

**Technical Requirements**
- Practical knowledge of VPC networking, IAM least-privilege policy design, event-driven Lambda architecture, DynamoDB single-table design, and Amazon Bedrock Agent/Action Group configuration.
- Testing tools: `nmap` for port-scan simulation, manual SSH brute-force simulation, and traffic-spike testing to validate detection logic.

### 5. Timeline & Milestones
**Project Timeline** (12 weeks, ~3 months)
- Weeks 1-3: Onboarding, topic assignment, initial network design (VPC, EC2, Security Group).
- Weeks 4-5: VPC Flow Logs, S3 data lake, ingestion pipeline (Lambda + DynamoDB).
- Weeks 6-8: Bedrock Agent research and implementation of all 4 Action Groups.
- Weeks 9-10: Guardrails, CloudWatch Dashboard, realistic attack scenario testing.
- Weeks 11-12: AWS Well-Architected review, security hardening, final report.

### 6. Budget Estimation
The platform is fully serverless and event-driven, so cost scales with actual traffic volume rather than fixed infrastructure. Primary cost drivers are:
- **Amazon Bedrock Agent invocations** (charged per token, largest variable cost).
- **AWS Lambda** invocations and duration (within Free Tier for typical lab-scale traffic).
- **Amazon DynamoDB** on-demand read/write capacity.
- **Amazon S3** storage for raw Flow Logs (with lifecycle rules recommended for cost control).
- **EC2** t3.micro (Free Tier eligible for the first 12 months).

An exact AWS Pricing Calculator estimate depends on final traffic volume and Bedrock invocation frequency during testing; a detailed cost breakdown will be attached as a separate estimation file once testing volume is finalized.

### 7. Risk Assessment
#### Risk Matrix
- Bedrock Agent quota/rate limits: Medium impact, medium probability (new accounts have lower default quotas).
- False positives/negatives in anomaly detection: Medium impact, medium probability.
- Accidental real IP blocking during testing: High impact, low probability (mitigated by `REAL_BLOCK_ENABLED=false` default).
- Single point of failure (Single-AZ): Medium impact, low probability during a short-term lab project.

#### Mitigation Strategies
- Quota: Fallback model selection, request throttling awareness.
- Detection accuracy: Whitelist + deduplication + escalation logic to reduce noise.
- Blocking safety: Safe-by-default logged-only mode; real blocking requires explicit opt-in.
- Reliability: Dead Letter Queue on critical Lambdas to prevent silent event loss.

#### Contingency Plans
- `SYSTEM_PAUSED` kill-switch to halt the entire pipeline instantly if unexpected behavior occurs.
- Manual review of DynamoDB audit trail if automated response needs to be verified or reverted.

### 8. Expected Outcomes
#### Technical Improvements
Near real-time autonomous detection and response replacing manual log review.
A reusable reference architecture for AI Agent-driven security automation on AWS.
#### Long-term Value
A working demonstration of applying generative AI (Amazon Bedrock Agent) to a real operational security use case, extensible to GuardDuty integration, Multi-AZ, and Infrastructure as Code in future iterations.