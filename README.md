# Agent Action Boundary

Proof-gated AWS deployment guardrails for AI coding agents.

![Agent Action Boundary logo](assets/logo.png)

AI coding agents can now generate and deploy cloud infrastructure, but teams should not give them unrestricted AWS administrator access. Agent Action Boundary is a copy-paste prompt that makes Kiro, Claude Code, Cursor, and similar tools generate a safe deployment boundary before they touch AWS.

The prompt asks an AI coding agent to produce:

- Least-privilege IAM permission boundaries for agent-driven deployment.
- A scoped deployment role with short sessions and configurable trust.
- CloudTrail, EventBridge, CloudWatch, SNS, IAM Access Analyzer, AWS Budgets, and optional AWS Organizations SCP guardrails.
- An `agent-action-boundary.json` contract that classifies allowed, denied, and approval-required actions.
- Policy simulation and negative tests that prove dangerous actions are blocked.
- A verification report with policy hashes and PASS/FAIL evidence.
- A human approval path for high-risk or high-cost AWS actions.

## Why This Exists

Most AWS prompts help developers build a workload. This prompt secures the act of letting an AI agent build AWS workloads.

It is designed for startups and small engineering teams that want the speed of agentic coding without handing an AI assistant broad cloud powers. The default stack is intentionally lightweight, sandbox-first, and cost-bounded.

## Files

- [PROMPT.md](PROMPT.md): the complete copy-paste prompt.
- [SUBMISSION.md](SUBMISSION.md): DoraHacks submission copy.
- [docs/competitor-analysis.md](docs/competitor-analysis.md): challenge and competitor research.
- [assets/logo.png](assets/logo.png): generated project logo for DoraHacks.

## Intended AWS Services

- IAM
- IAM Access Analyzer
- AWS Organizations SCPs optional
- CloudTrail
- S3
- KMS
- EventBridge
- CloudWatch Logs and Alarms
- SNS
- AWS Budgets
- AWS Config
- Optional Lambda kill-switch

## Well-Architected Fit

- Operational Excellence: repeatable scripts, runbooks, evidence reports.
- Security: least privilege, permission boundaries, audit trails, Access Analyzer, negative tests.
- Reliability: guardrails are designed so the agent role cannot disable them.
- Performance Efficiency: no heavy default compute.
- Cost Optimization: budget alerts, default sandbox budget, approval path for costly actions.
- Sustainability: low-idle-cost defaults, retention controls, cleanup workflow.

## DoraHacks

This repository supports a submission to the AWS Prompt the Planet Challenge.
