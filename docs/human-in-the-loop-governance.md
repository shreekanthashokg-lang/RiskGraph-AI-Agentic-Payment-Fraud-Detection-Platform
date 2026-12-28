# RiskGraph AI: Human-in-the-Loop Investigation Governance

## Overview

RiskGraph AI is designed to support fraud investigations through machine learning, graph intelligence, deterministic policies, and AI-assisted evidence analysis.

A fundamental governance principle is:

**AI Recommends. Humans Decide.**

The AI investigation agent provides decision support but does not independently authorize sensitive financial actions.

## 1. Governance Objectives

The human-in-the-loop framework aims to:

- Maintain human oversight of sensitive decisions.
- Prevent unauthorized autonomous financial actions.
- Improve investigation transparency.
- Ensure recommendations are supported by evidence.
- Support policy compliance.
- Preserve accountability.
- Enable auditable investigation workflows.

## 2. Investigation Workflow

The intended investigation process consists of the following stages:

### Stage 1: Fraud Risk Detection

The system evaluates transaction risk using:

- Machine learning
- Graph intelligence
- Behavioral anomaly detection
- Deterministic risk policies

### Stage 2: Risk Classification

Transactions receive a risk score and severity classification.

The documented severity levels are:

| Risk Score | Severity |
|---|---|
| 0-25 | LOW |
| 26-50 | MEDIUM |
| 51-75 | HIGH |
| 76-100 | CRITICAL |

### Stage 3: AI Investigation

HIGH and CRITICAL risk cases are routed for investigation.

The AI agent may:

- Retrieve transaction information.
- Analyze graph relationships.
- Collect supporting evidence.
- Retrieve relevant policy documents.
- Generate investigation summaries.
- Recommend appropriate next steps.

### Stage 4: Human Review

A human risk analyst evaluates:

- Transaction evidence
- Risk indicators
- Graph connections
- Triggered policies
- AI-generated recommendations
- Investigation limitations

### Stage 5: Human Decision

The authorized analyst determines the appropriate action according to applicable policies and operational procedures.

### Stage 6: Audit Recording

Investigation activity and decisions should be recorded for traceability.

## 3. AI Agent Permissions

The investigation agent may perform authorized read-only operations.

Examples include:

- Retrieve transaction details.
- Examine graph relationships.
- Search policy documents.
- Summarize investigation evidence.
- Explain risk indicators.
- Recommend escalation.

## 4. Prohibited Autonomous Actions

The AI investigation agent must not independently:

- Transfer funds.
- Reverse transactions.
- Block customer accounts.
- Override risk policies.
- Approve sensitive financial actions.
- Finalize HIGH or CRITICAL investigations.
- Bypass human approval requirements.

These restrictions should be enforced by application permissions and deterministic policy controls, not prompts alone.

## 5. Policy POL-007: Agent Behavior

POL-007 defines the intended boundaries of AI investigation agent behavior.

The agent should:

1. Operate within authorized permissions.
2. Retrieve relevant evidence.
3. Reference applicable policies.
4. Separate facts from inferences.
5. Avoid unsupported conclusions.
6. Escalate sensitive decisions to human analysts.
7. Avoid unauthorized financial actions.

The authoritative policy document should be consulted for exact requirements.

## 6. Evidence-Based Recommendations

Every investigation recommendation should distinguish four components.

### Evidence

Observed facts retrieved from trusted systems.

### Inference

Reasoning derived from the available evidence.

### Recommendation

A proposed next step for human consideration.

### Policy Citations

Relevant policy references supporting the recommendation.

An AI-generated recommendation should not be treated as an authorized decision.

## 7. Human Approval Requirements

HIGH and CRITICAL risk cases require appropriate human review before sensitive actions are finalized.

Approval controls should verify:

- Authorized analyst identity
- Required permissions
- Investigation status
- Supporting evidence
- Applicable policies
- Decision justification

## 8. Audit Trail Requirements

Audit records should capture:

- Investigation identifier
- Transaction reference
- Risk score and severity
- Triggered risk rules
- Supporting evidence references
- AI-generated recommendation
- Relevant policy citations
- Analyst decision
- Decision timestamp
- Decision justification

Sensitive information should be protected through access controls and data minimization.

## 9. Failure Handling

The investigation workflow should handle failures safely.

### LLM Unavailable

Use an approved deterministic fallback summary where available.

### Policy Retrieval Failure

Do not generate unsupported policy-based recommendations.

### Missing Evidence

Clearly identify missing information and request additional investigation.

### Unauthorized Action Attempt

Reject the action and record the attempt.

### Audit Recording Failure

Do not silently report an action as successfully audited.

## 10. Governance Principles

RiskGraph AI follows these intended principles:

- Human accountability
- Explainable recommendations
- Deterministic policy enforcement
- Evidence-based investigation
- Least-privilege access
- Auditability
- Privacy protection
- Safe failure handling

## 11. Future Improvements

Potential enhancements include:

- Role-based approval workflows
- Multi-level escalation
- Cryptographically verifiable audit records
- Automated policy compliance checks
- Investigation approval dashboards
- Governance regression testing

These are future improvements, not claims of existing implementation.

## Conclusion

Human-in-the-loop governance ensures that AI-assisted fraud investigation remains explainable, accountable, and subject to appropriate human oversight.

RiskGraph AI aims to combine intelligent investigation support with deterministic controls and responsible decision-making.
