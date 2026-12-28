# RiskGraph AI: Explainable Fraud Risk Scoring

## Overview

RiskGraph AI is designed to support payment fraud investigations through a layered risk assessment architecture.

The platform combines machine learning, relationship graphs, behavioral anomaly detection, and deterministic risk policies.

The objective is to provide transparent risk assessments that support human decision-making.

## 1. Machine Learning Risk Signals

Machine learning models analyze transaction characteristics and historical behavior.

Example features include:

- Transaction amount
- Customer spending history
- Transaction velocity
- Geographic mismatch
- Authentication failures
- Previous fraud alerts
- Merchant category
- Payment channel

The ML layer produces a fraud risk estimate.

A high fraud probability does not automatically establish that a transaction is fraudulent.

## 2. Graph-Based Risk Intelligence

Graph analysis identifies relationships between payment ecosystem entities.

### Graph Entities

- Customers
- Devices
- IP addresses
- Beneficiaries
- Merchants

### Suspicious Relationship Patterns

- Multiple customers sharing one device
- Multiple accounts transferring to one beneficiary
- Coordinated transaction activity
- Shared infrastructure across suspicious accounts
- Unusual connected transaction clusters

Graph relationships provide additional investigation signals.

Shared infrastructure alone does not prove fraudulent activity.

## 3. Behavioral Anomaly Detection

Behavioral anomaly detection identifies unusual transaction patterns.

Examples include:

- Sudden spending increases
- Unusual transaction velocity
- Unexpected geographic activity
- Rare transaction combinations
- Significant deviations from historical behavior

Anomalies indicate unusual activity, not necessarily confirmed fraud.

## 4. Deterministic Risk Policies

RiskGraph AI incorporates rule-based risk signals.

Examples include:

- High transaction amount
- Geographic mismatch
- Repeated authentication failures
- Previous fraud alerts
- Suspicious transaction velocity

Deterministic rules support consistent and explainable risk assessments.

## 5. Risk Aggregation

RiskGraph AI combines multiple signals to produce a final risk score.

Risk inputs may include:

1. Machine learning risk score
2. Graph relationship risk score
3. Behavioral anomaly score
4. Deterministic policy signals

The aggregation method should be version-controlled, tested, and documented.

This document does not define or modify production scoring weights.

## 6. Risk Severity Classification

The documented project severity bands are:

| Risk Score | Severity |
|---|---|
| 0-25 | LOW |
| 26-50 | MEDIUM |
| 51-75 | HIGH |
| 76-100 | CRITICAL |

Boundary handling and score rounding should be validated against the implementation.

## 7. Explainability Requirements

Every risk assessment should communicate:

- Relevant risk indicators
- Supporting transaction evidence
- Graph relationship findings
- Triggered policy rules
- Risk severity
- Important limitations

## 8. Human-in-the-Loop Governance

RiskGraph AI follows the principle:

AI Recommends. Humans Decide.

The AI investigation agent should not independently:

- Block customer accounts
- Reverse transactions
- Transfer funds
- Override risk policies
- Finalize high-risk investigations

High-risk decisions require appropriate human oversight.

## 9. Responsible Fraud Investigation

Risk scores are decision-support indicators.

They should not be interpreted as definitive proof of fraud.

Analysts should evaluate supporting evidence, relevant policies, and operational context before taking action.

## Conclusion

Explainable fraud risk scoring improves transparency, auditability, and analyst confidence.

RiskGraph AI aims to combine intelligent detection with responsible investigation governance.
