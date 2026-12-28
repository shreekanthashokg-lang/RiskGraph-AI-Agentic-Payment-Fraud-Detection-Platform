# RiskGraph AI: ML Fraud Model Monitoring and Evaluation

## Overview

RiskGraph AI uses machine learning to assess transaction-level fraud risk.

Reliable evaluation is essential because fraud detection involves highly imbalanced datasets, changing attack patterns, and important tradeoffs between false positives and false negatives.

This guide documents recommended evaluation and monitoring practices for the fraud detection pipeline.

## 1. Fraud Detection Dataset

The project reports the following dataset characteristics:

| Parameter | Reported Value |
|---|---|
| Transactions | 299,695 |
| Customers | 6,000 |
| Fraud Rate | 2.21% |

These figures are project-reported and should be verified against the dataset and training artifacts.

### Class Imbalance

Fraudulent transactions represent a small proportion of total transactions.

A model that predicts every transaction as legitimate may achieve high accuracy while failing to identify fraud.

Therefore, accuracy should not be used as the only evaluation metric.

## 2. Model Evaluation Metrics

### ROC-AUC

ROC-AUC measures how effectively a model ranks positive examples above negative examples across classification thresholds.

Higher values generally indicate better discrimination.

### PR-AUC

PR-AUC summarizes the precision-recall relationship.

It is especially useful when evaluating fraud detection models with highly imbalanced datasets.

The calculation method should be documented because average precision and trapezoidal PR-AUC can differ.

### Precision

Precision measures the proportion of predicted fraud cases that are actually fraudulent.

Precision = TP / (TP + FP)

### Recall

Recall measures the proportion of actual fraud cases detected by the model.

Recall = TP / (TP + FN)

### F1 Score

F1 combines precision and recall using their harmonic mean.

F1 = 2 × Precision × Recall / (Precision + Recall)

## 3. Reported Model Performance

The project description reports:

| Metric | Reported Score |
|---|---|
| ROC-AUC | 0.982 |
| PR-AUC | 0.780 |
| Precision | 0.80 |
| Recall | 0.73 |
| F1 Score | 0.76 |

These are reported project results, not independently verified benchmarks.

Before using these figures for production claims, verify:

- Dataset version
- Train-test split
- Evaluation methodology
- Fraud prevalence
- Decision threshold
- Model artifact version
- Reproducibility of results

## 4. Confusion Matrix

A confusion matrix contains four outcomes.

### True Positive (TP)

A fraudulent transaction correctly identified as fraud.

### True Negative (TN)

A legitimate transaction correctly identified as legitimate.

### False Positive (FP)

A legitimate transaction incorrectly flagged as fraud.

### False Negative (FN)

A fraudulent transaction incorrectly classified as legitimate.

## 5. False-Positive and False-Negative Tradeoffs

Fraud detection systems must balance different operational costs.

### False Positives

Potential consequences include:

- Unnecessary investigation workload
- Customer inconvenience
- Delayed legitimate payments
- Reduced customer trust

### False Negatives

Potential consequences include:

- Undetected fraud
- Financial losses
- Additional investigation costs
- Increased operational risk

Threshold selection should consider both model performance and operational requirements.

## 6. Fraud Detection Threshold Selection

A classification threshold determines when a fraud probability is converted into a predicted class.

Lower thresholds may increase recall while also increasing false positives.

Higher thresholds may improve precision but miss additional fraud cases.

Thresholds should be evaluated using validation data and documented operational objectives.

The ML classification threshold should not be confused with the final aggregated risk severity bands.

## 7. Data Leakage Prevention

Feature engineering must use only information available before the transaction being scored.

Examples include:

- Historical transaction velocity
- Previous fraud alerts
- Past spending behavior
- Historical authentication failures

Future transaction outcomes must not influence historical model predictions.

Temporal validation is recommended for realistic fraud detection evaluation.

## 8. Data Drift

Data drift occurs when the statistical distribution of model inputs changes.

Examples include:

- Changes in transaction amounts
- New payment channels
- Different geographic activity
- Changes in customer behavior
- New merchant categories

Monitoring should identify significant distribution changes.

## 9. Concept Drift

Concept drift occurs when the relationship between input features and fraud outcomes changes.

Examples include:

- Emerging fraud strategies
- New account takeover techniques
- Changing mule account behavior
- New coordinated fraud patterns

Concept drift may reduce model performance even when the input distribution appears stable.

## 10. Recommended Monitoring Metrics

Potential monitoring indicators include:

- Fraud prevalence
- Precision
- Recall
- PR-AUC
- ROC-AUC
- False-positive rate
- False-negative rate
- Model prediction distribution
- Feature drift
- Missing feature rates
- Prediction latency
- Model availability

Performance metrics requiring ground-truth labels should account for delayed fraud confirmation.

## 11. Model Retraining Considerations

Retraining may be considered when:

- Performance degrades significantly.
- New fraud patterns emerge.
- Feature distributions change.
- Sufficient new labeled data becomes available.
- Business requirements change.

Retraining should include validation, testing, and appropriate approval before deployment.

## 12. Model Governance

Recommended governance practices include:

- Model version tracking
- Dataset version tracking
- Reproducible training
- Documented evaluation thresholds
- Model artifact integrity checks
- Performance monitoring
- Rollback procedures
- Human oversight

## 13. Future Improvements

Potential enhancements include:

- Automated drift detection
- Model performance dashboards
- Scheduled evaluation pipelines
- Threshold optimization
- SHAP-based explanations
- Continuous model monitoring
- Automated retraining workflows

These are future improvements, not claims of existing functionality.

## Conclusion

Reliable fraud detection requires more than a high model accuracy score.

RiskGraph AI's evaluation framework should prioritize precision, recall, PR-AUC, operational tradeoffs, data quality, and continuous monitoring.

Transparent evaluation supports more reliable and accountable payment risk management.
