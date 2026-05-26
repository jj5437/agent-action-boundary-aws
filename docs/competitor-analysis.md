# AWS Prompt the Planet Challenge Analysis

Date: 2026-05-26

## Challenge Requirements

The challenge asks for a production-ready prompt, not merely an application idea. The submitted BUIDL should include the full copy-paste prompt exactly as a developer would use it with an AI assistant, plus enough context for others to understand when and how to use it.

Core requirements:

- Complete prompt in the Details section.
- Prerequisites such as AWS account setup, permissions, tooling, and existing resources.
- Use case, target user, and expected outcome.
- Troubleshooting guidance.
- AWS services used.
- Alignment with the AWS Well-Architected Framework.
- Production readiness: security, monitoring, cost controls, validation, and documentation.
- Clear, actionable steps with examples and decision points.

Prize:

- 10 winners receive USD 5,000 in AWS Activate Credits each.
- Winners may be featured in the AWS Startups Prompt Library.

Timeline:

- Submission opened: 2026-03-10.
- Deadline shown on DoraHacks page: 2026-06-10 23:59.
- Page text also contains an older guideline line saying March 1 to June 1; the visible event timeline should be treated as authoritative.

## Data Collected

- Full list page: 94 submitted BUIDLs.
- Detail pages: 30 successfully captured before browser/platform policy blocked further detail-page navigation.
- Remaining 64 entries were analyzed from title, short description, category, and visible list metadata.

Local evidence:

- `research/dorahacks_detail.txt`
- `research/buidl_links_all.json`
- `research/buidl_scrape_manifest.json`
- `research/buidls/*.txt` for captured details.

## Market Map

Category distribution from the 94 visible submissions:

- AI / Robotics: 65
- Other: 25
- Crypto / Web3: 1
- Space: 1
- Other mixed/misparsed tags: 2

Common themes:

- Cost / FinOps: 31 entries mention cost, budget, FinOps, or bill prevention.
- Serverless: 21 entries.
- Security: 19 entries.
- Bedrock / AI infra: 12 entries.
- RAG: 12 entries.
- SaaS: 10 entries.
- Observability: 8 entries.
- Terraform: 9 entries.
- GuardDuty: 3 entries.
- HIPAA: 2 entries.
- Supply chain: 1 entry.
- Webhook pipeline: 1 entry.

## Strongest Competitors

1. Proof-Gated HIPAA-Aligned Enclave

Strengths:
- Very strong positioning: regulated workload with evidence, not just configuration.
- Has a complete Master Prompt.
- Uses negative tests and verifiable artifacts.
- Clear gap claim: HIPAA-aligned prompt missing from library.

Weaknesses:
- Narrow healthcare / PHI persona.
- Heavy Terraform and compliance scope may intimidate beginners.
- HIPAA wording needs careful disclaimers to avoid implying certification.

2. Kill-Switch That Proves It Fired

Strengths:
- Excellent hook: proves the kill-switch actually fired.
- Strong evidence story: Budgets event, WAF block, Lambda concurrency, ALB 403.
- Solves a widely understood pain point.

Weaknesses:
- FinOps kill-switch is crowded.
- Can be perceived as destructive unless rollback and blast-radius rules are extremely clear.

3. SaaS Day-One Control Plane Builder

Strengths:
- Broad founder/startup appeal.
- Strong production surface: auth, API, database, workers, observability, CI/CD, security, cost controls.
- CDK TypeScript is approachable for app teams.

Weaknesses:
- SaaS starter kits are common in the field.
- Large scope may reduce trust unless validation is very crisp.

4. DroidSentinel

Strengths:
- Specific underserved use case: serverless APK security pipeline.
- Strong pain claim and workflow specificity.
- Differentiated from generic AWS infrastructure prompts.

Weaknesses:
- Android security is niche relative to AWS Startups Prompt Library audience.
- May rely on external scanning tools, increasing operational complexity.

5. Bedrock / AI Observability Series

Strengths:
- Timely and relevant to AI-native teams.
- Specific metrics: token attribution, SLOs, routing, fallback.
- Strong cost-optimization angle.

Weaknesses:
- Several entries are in a series, which can split impact.
- Some list cards do not clearly state a full copy-paste prompt exists.

## Competitor Pattern Analysis

What strong entries do well:

- They make a sharp promise in the title.
- They frame the prompt as deployable, not advisory.
- They include verification, validation, or negative tests.
- They mention cost controls and security controls explicitly.
- They connect to a concrete startup pain point.

Common weaknesses:

- Many entries describe what the prompt does but may not include the full verbatim prompt.
- Many are crowded around RAG, FinOps, SaaS starters, and generic deployment.
- Some promise "production-ready" without proof gates.
- Some are too broad, making them hard to verify.
- Very few focus on agentic coding safety itself, despite the challenge explicitly encouraging agentic tools.

## Best Strategic Gap

Recommended BUIDL:

**Agent Action Boundary: Proof-Gated AWS Deployment Guardrails for AI Coding Agents**

Why this is the strongest opening:

- The challenge explicitly encourages Kiro and other agentic coding tools.
- Most competitors use agents to generate infrastructure, but few protect against agent mistakes.
- It is broadly useful across all other AWS prompts: any team letting Claude Code, Kiro, Cursor, or another agent touch AWS needs guardrails.
- It fits AWS Well-Architected perfectly: security, operational excellence, reliability, and cost optimization.
- It can be proof-gated with safe negative tests, a scoring rubric, IAM policy simulation, CloudFormation/Terraform scanning, and budget blast-radius checks.

Our differentiation:

- We are not another deployment prompt.
- We are the safety layer before any AI-generated deployment reaches AWS.
- We require machine-checkable evidence before the agent can proceed.

## Submission Recommendation

Submit a prompt that generates:

- A least-privilege IAM permission boundary for AI coding agents.
- A sandbox AWS account or OU guardrail plan.
- SCPs, IAM policies, CloudTrail, EventBridge, Config, Security Hub, Access Analyzer, Budgets, and optional CodeBuild validation.
- A pre-deploy "action boundary contract" describing allowed, denied, and approval-required operations.
- A proof bundle with policy simulation results and negative tests.
- A rollback and break-glass procedure.

Judging fit:

- Clear and actionable: copy-paste prompt with exact outputs.
- Production-ready: account boundary, IAM, logging, alerts, budget guardrails.
- Well-documented: prerequisites, examples, troubleshooting, expected output.
- AWS best practices: least privilege, auditability, separation of duties, Well-Architected alignment.
