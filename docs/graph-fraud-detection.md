# RiskGraph AI: Graph-Based Fraud Detection

## Overview

RiskGraph AI uses relationship intelligence to identify suspicious connections between entities in payment ecosystems.

Traditional fraud detection evaluates individual transactions.

Graph-based fraud detection examines relationships between customers, devices, IP addresses, merchants, and beneficiaries.

This approach helps investigators identify coordinated patterns that may not be visible through transaction-level analysis alone.

## 1. Graph-Based Fraud Intelligence

A graph represents entities as nodes and relationships as edges.

### Nodes

RiskGraph AI models the following entities:

- Customer
- Device
- IP Address
- Beneficiary
- Merchant

### Edges

Relationships may include:

- USES_DEVICE
- USES_IP
- PAYS_TO
- PURCHASES_FROM

These relationships allow investigators to analyze connected activity.

## 2. Shared Device Detection

Multiple customer accounts using the same device may indicate unusual account relationships.

### Example

Customer A uses Device X.

Customer B uses Device X.

Customer C uses Device X.

This creates a shared-device relationship.

### Investigation Considerations

- Number of connected accounts
- Account creation patterns
- Transaction velocity
- Authentication failures
- Historical fraud indicators

Shared devices are not automatically evidence of fraud.

Legitimate users may share devices.

## 3. Shared IP Address Analysis

Multiple accounts operating through the same IP address may indicate shared infrastructure.

Potential investigation signals include:

- Large numbers of accounts using one IP
- Unusual geographic activity
- Repeated authentication failures
- Coordinated transaction timing

### False-Positive Considerations

Shared IP addresses may also occur through:

- Corporate networks
- Public Wi-Fi
- Mobile carrier networks
- Shared households
- Network address translation

IP sharing alone should not trigger a definitive fraud conclusion.

## 4. Beneficiary Network Analysis

A beneficiary network connects customers to payment recipients.

### Example

Customer A pays Beneficiary Z.

Customer B pays Beneficiary Z.

Customer C pays Beneficiary Z.

A shared beneficiary may warrant investigation when combined with other suspicious signals.

### Investigation Indicators

- Unusual transaction frequency
- Rapid fund movement
- Repeated high-risk transactions
- Newly created accounts
- Shared devices or infrastructure

## 5. Connected Component Analysis

Connected components represent groups of entities linked through graph relationships.

Graph analysis can help identify:

- Closely connected account groups
- Shared infrastructure clusters
- Suspicious beneficiary networks
- Potential coordinated activity

### Important Limitation

A connected component is not necessarily a fraud ring.

Investigators must evaluate additional evidence before classifying activity as suspicious.

## 6. Graph Risk Indicators

Potential graph-based risk indicators include:

1. Number of accounts sharing a device
2. Number of accounts sharing an IP
3. Beneficiary concentration
4. Connected component size
5. Historical fraud indicators within connected entities
6. Unusual transaction activity across related accounts

RiskGraph AI can use these indicators to support graph risk assessment.

## 7. Graph Risk Scoring

The project architecture describes a graph risk score between 0.0 and 1.0.

A higher score indicates stronger graph-based risk signals according to the configured scoring methodology.

The score should be interpreted alongside:

- ML fraud probability
- Behavioral anomaly signals
- Deterministic policy rules
- Transaction context

This document does not define or modify the implemented scoring formula.

## 8. Integration with Risk Aggregation

Graph risk signals contribute to the broader risk assessment architecture.

The risk aggregation layer combines:

- Machine learning signals
- Graph intelligence
- Behavioral anomaly detection
- Deterministic risk policies

The resulting assessment supports risk classification and investigation prioritization.

## 9. AI Investigation Integration

For high-risk cases, graph evidence can support investigation summaries.

An investigation should distinguish:

### Evidence

Observed relationships between entities.

### Inference

Possible explanations derived from the evidence.

### Recommendation

Suggested investigation actions.

### Policy References

Relevant internal policies supporting recommendations.

## 10. Human-in-the-Loop Governance

RiskGraph AI follows the principle:

AI Recommends. Humans Decide.

Graph intelligence supports investigation but should not independently authorize financial actions.

Human analysts remain responsible for decisions requiring manual review.

## 11. Privacy and Security

Graph analysis may involve sensitive relationship information.

Recommended safeguards include:

- Data minimization
- Access controls
- Secure identifier handling
- Audit logging
- Retention policies
- Privacy-conscious investigation workflows

## 12. Future Improvements

Potential enhancements include:

- Neo4j integration
- Graph Neural Networks
- Advanced community detection
- Temporal graph analysis
- Fraud ring visualization
- Cross-merchant relationship intelligence

These are roadmap opportunities, not claims of existing implementation.

## Conclusion

Graph-based relationship intelligence helps RiskGraph AI identify coordinated activity that transaction-level models may overlook.

Combining graph evidence with machine learning, deterministic policies, and human oversight supports more explainable fraud investigations.
