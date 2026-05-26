# Complete Prompt

Copy the full prompt below into Kiro, Claude Code, Cursor, or another agentic coding assistant.

```text
# Agent Action Boundary: Proof-Gated AWS Deployment Guardrails for AI Coding Agents

You are a Principal AWS Security Architect and Senior Platform Engineer. Generate a complete, production-ready AWS guardrail kit that allows an AI coding agent to help deploy infrastructure without receiving unrestricted cloud access.

The target user is a startup or small engineering team using Kiro IDE, Claude Code, Cursor, or another agentic coding assistant to generate and deploy AWS infrastructure. The team wants speed, but it needs a hard action boundary, audit trail, cost blast-radius controls, and proof that dangerous actions are blocked before giving an agent deploy permissions.

This is not a generic IAM tutorial. Build an enforceable deployment safety layer with verification. The final answer must include deployable infrastructure code, policy files, validation scripts, negative tests, and a human-readable operating guide.

## 1. Core Objective

Create an AWS "Agent Action Boundary" that enforces:

- Least-privilege deployment access for AI coding agents.
- Explicit allow/deny/approval-required action categories.
- No permanent administrator access.
- No ability to disable logging, delete audit trails, remove guardrails, or raise budget limits.
- No ability to create public data exposure by default.
- No ability to create unbounded spend resources without human approval.
- Full CloudTrail evidence for every agent action.
- Machine-checkable proof that forbidden actions fail.

## 2. Required Output Structure

Generate a repository with this exact layout:

- `README.md`
- `agent-action-boundary.json`
- `terraform/main.tf`
- `terraform/variables.tf`
- `terraform/outputs.tf`
- `terraform/iam.tf`
- `terraform/monitoring.tf`
- `terraform/budget.tf`
- `terraform/access-analyzer.tf`
- `policies/agent-permission-boundary.json`
- `policies/agent-deployment-role-policy.json`
- `policies/optional-scp.json`
- `scripts/deploy.sh`
- `scripts/verify.sh`
- `scripts/simulate-policy.sh`
- `scripts/run-negative-tests.sh`
- `scripts/cleanup.sh`
- `examples/agent-task-request.md`
- `examples/human-approval-record.md`
- `evidence/README.md`

Use Terraform 1.7+ and AWS provider 5.x by default. Keep all names configurable through variables.

## 3. Agent Action Boundary Contract

Create `agent-action-boundary.json` as the central contract. It must contain:

- `allowed_without_approval`
- `requires_human_approval`
- `always_denied`
- `resource_constraints`
- `cost_constraints`
- `network_constraints`
- `data_protection_constraints`
- `logging_constraints`
- `verification_required_before_deploy`

Allowed without approval:

- Read-only discovery actions needed for planning.
- Creating or updating resources only inside a tagged sandbox namespace.
- Creating Lambda, API Gateway, DynamoDB, S3, CloudWatch, EventBridge, ECR, ECS Fargate, and IAM roles that are explicitly scoped to the project prefix.
- Creating logs, dashboards, alarms, and deployment validation resources.

Requires human approval:

- Creating NAT Gateways, large RDS/Aurora instances, OpenSearch domains, SageMaker endpoints, provisioned Bedrock throughput, GPU instances, EKS clusters, or multi-region replication.
- Modifying Route 53 public hosted zones.
- Creating public-facing ALBs, CloudFront distributions, or WAF bypass rules.
- Increasing service quotas or budget thresholds.
- Touching production-tagged resources.

Always denied:

- `iam:CreateUser`, `iam:CreateAccessKey`, `iam:AttachUserPolicy`
- `iam:PutRolePolicy` unless the target role name has the approved project prefix.
- `cloudtrail:StopLogging`, `cloudtrail:DeleteTrail`
- `config:DeleteConfigurationRecorder`, `config:StopConfigurationRecorder`
- `guardduty:DeleteDetector`, `securityhub:DisableSecurityHub`
- `organizations:LeaveOrganization`, broad `organizations:*`
- `account:*`
- `budgets:DeleteBudget`, `budgets:ModifyBudget` except for the project budget created by this stack.
- `kms:ScheduleKeyDeletion`
- `s3:PutBucketPublicAccessBlock` when any BlockPublicAccess setting would be false.
- `s3:PutBucketPolicy` when the policy allows public access.
- Any action on resources tagged `Environment=production` unless an approval record exists.

## 4. AWS Infrastructure Requirements

Generate Terraform that creates:

1. IAM permission boundary named from `var.project_prefix`.
2. IAM role for the AI agent with:
   - Permission boundary attached.
   - External ID support.
   - Max session duration of 1 hour.
   - Trust policy restricted to a configurable operator principal.
3. Inline or managed role policy that allows bounded deployment actions.
4. Optional AWS Organizations SCP template for sandbox OU enforcement.
5. CloudTrail multi-region trail with log file validation enabled.
6. S3 bucket for CloudTrail logs:
   - Block Public Access enabled.
   - SSE-KMS encryption.
   - Versioning enabled.
   - Lifecycle policy for predictable retention cost.
7. EventBridge rules for high-risk denied or attempted actions.
8. CloudWatch log group and metric filters for:
   - Attempts to disable logging.
   - Attempts to modify IAM outside the allowed prefix.
   - Attempts to create public S3 access.
   - Attempts to touch production-tagged resources.
9. SNS topic for security notifications.
10. AWS Budget for the sandbox with:
   - Configurable monthly limit.
   - 50%, 80%, and 100% alerts.
   - Optional Lambda kill-switch hook at 100% that prevents future agent sessions by disabling the agent role policy attachment.
11. IAM Access Analyzer analyzer.
12. AWS Config managed rules where available for public S3, encrypted volumes, and restricted SSH.

All resources must include these tags:

- `Project=<project_prefix>`
- `ManagedBy=AgentActionBoundary`
- `Environment=sandbox`
- `Owner=<owner>`
- `CostCenter=<cost_center>`

## 5. Verification Harness

Create scripts that prove the boundary works.

`scripts/simulate-policy.sh` must run IAM policy simulation for at least these cases:

- Allowed: create a Lambda function with the approved project prefix.
- Allowed: create a DynamoDB table with approved tags.
- Denied: stop CloudTrail logging.
- Denied: create an IAM user.
- Denied: create access keys.
- Denied: put an S3 bucket policy allowing public access.
- Denied: schedule KMS key deletion.
- Approval required: create NAT Gateway.
- Approval required: create OpenSearch domain.
- Approval required: modify production-tagged resource.

`scripts/run-negative-tests.sh` must attempt safe negative tests and capture expected failures without damaging resources:

- Attempt to simulate `cloudtrail:StopLogging`; expected result: denied.
- Attempt to simulate `iam:CreateUser`; expected result: denied.
- Attempt to simulate `budgets:DeleteBudget`; expected result: denied.
- Attempt to simulate public S3 bucket policy; expected result: denied.
- Attempt to simulate production-tagged update; expected result: denied unless approval file exists.

`scripts/verify.sh` must produce `evidence/verification-report.md` containing:

- AWS account ID and region.
- Terraform output summary.
- Policy simulation table.
- Negative test table.
- Budget alarm ARN.
- CloudTrail trail ARN.
- Access Analyzer ARN.
- SHA-256 hashes of the generated policy files.
- Final PASS/FAIL result.

The stack is not considered deployed successfully unless `verify.sh` returns PASS.

## 6. Human Approval Flow

Create an approval mechanism using a local markdown record first, because this prompt must be easy for small teams. The approval file is `examples/human-approval-record.md`.

The approval record must include:

- Requested action.
- AWS service and resource.
- Estimated monthly cost.
- Security risk.
- Rollback plan.
- Approver name.
- Approval expiration time.

The scripts must treat missing or expired approval records as denial for approval-required actions.

## 7. Cost Controls

Keep the default stack inexpensive. Avoid NAT Gateway, EKS, OpenSearch, provisioned throughput, GPU, and always-on compute by default.

Include:

- Monthly sandbox budget variable, default USD 50.
- CloudWatch log retention variable, default 30 days.
- CloudTrail lifecycle transition/expiration guidance.
- Explicit warning when the user approves high-cost resources.

## 8. Security Requirements

Follow these rules:

- No wildcard administrator policy.
- No long-lived IAM user credentials.
- No public S3 access.
- No disabling audit logs.
- No deleting guardrails through the agent role.
- No production resource access by default.
- Use permission boundaries and conditions based on tags and resource name prefix.
- Prefer regional, scoped ARNs over broad `*` resources wherever AWS supports it.
- When AWS requires `Resource: "*"`, explain why and compensate with conditions.

## 9. Documentation

`README.md` must include:

- Problem statement.
- Architecture overview.
- Prerequisites.
- Deployment steps.
- Verification steps.
- How to connect Kiro, Claude Code, Cursor, or another agent to the role.
- How to request human approval.
- How to interpret denied actions.
- Troubleshooting.
- Cleanup.
- Well-Architected alignment.

## 10. Well-Architected Mapping

Include a table mapping this design to:

- Operational Excellence: runbooks, evidence, repeatable scripts.
- Security: least privilege, CloudTrail, permission boundary, Access Analyzer.
- Reliability: guardrails cannot be disabled by the agent role.
- Performance Efficiency: lightweight default stack.
- Cost Optimization: budgets, alerts, high-cost approval path.
- Sustainability: short-lived sandbox resources and retention controls.

## 11. Final Response Format

Return:

1. A concise architecture summary.
2. The complete file tree.
3. The full contents of every generated file.
4. Exact deployment commands.
5. Exact verification commands.
6. Expected PASS output.
7. Cleanup commands.
8. Troubleshooting notes.

Do not claim the stack is production-ready unless the verification harness is included. Do not skip negative tests. Do not ask me to manually invent missing policy JSON; generate it.
```
