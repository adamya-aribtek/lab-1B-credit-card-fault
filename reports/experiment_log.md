# Experiment Log — LAB 1B (Credit Card Fraud Detection)

This document records model experiments, configurations, and outcomes to ensure
traceability and reproducibility.

---

## Experiment 1 — Dummy Baseline
- Model: DummyClassifier (most_frequent)
- Purpose: Establish lower-bound performance
- PR-AUC: 0.0039
- Fraud recall: 0.0
- Conclusion: Confirms extreme class imbalance

---

## Experiment 2 — Logistic Regression (Unweighted)
- Model: LogisticRegression
- Features: All engineered features
- PR-AUC: 0.1648
- Fraud recall: 0.0
- Conclusion: Linear model fails to recover minority class

---

## Experiment 3 — Logistic Regression (Class Weighted)
- Model: LogisticRegression (class_weight=balanced)
- PR-AUC: 0.0433
- Recall @ 90% precision: 0.0
- Observation: Excessive false positives
- Conclusion: Class weighting alone insufficient

---

## Experiment 4 — Linear SVM (Balanced)
- Model: Linear SVM
- PR-AUC: 0.0055
- Conclusion: Ineffective at dataset scale and imbalance

---

## Experiment 5 — Random Forest (Balanced)
- Model: RandomForestClassifier
- PR-AUC: 0.6201
- Recall @ 90% precision: 0.3366
- Conclusion: Nonlinearity improves performance but recall remains limited

---

## Experiment 6 — LightGBM + SMOTE
- Model: LightGBM (lgb.train)
- Sampling:
  - Random undersampling
  - SMOTE (training only)
- PR-AUC: 0.8452
- Recall @ 90% precision: 0.6951
- Conclusion: Strong minority-class recovery and ranking performance

---

## Experiment 7 — Cost-Sensitive Threshold Optimization
- Cost assumptions:
  - False Negative = 500
  - False Positive = 5
- Optimal threshold: 0.30
- Fraud recall at optimal threshold: ~94%
- Conclusion: Cost-aware thresholding significantly reduces expected loss

---

## Final Decision
- Selected model: LightGBM + SMOTE
- Operating threshold: 0.30
- Rationale: Best trade-off between fraud recovery and operational cost