# LAB 1B — Credit Card Fraud Detection (Cost-Sensitive ML)

This project implements an end-to-end credit card fraud detection system on a
large-scale, highly imbalanced transaction dataset. The primary objective is to
design a model that maximizes fraud detection effectiveness while explicitly
accounting for the asymmetric costs of decision errors.

The work emphasizes imbalance-aware modeling, appropriate metric selection,
and business-aligned threshold optimization rather than accuracy-driven
evaluation.

---

## Problem Context

Credit card fraud detection is a high-stakes classification problem where:
- **False negatives (missed fraud)** lead to direct financial loss.
- **False positives (legitimate transactions flagged)** negatively impact
  customer experience and operational cost.

As a result, fraud detection systems must be evaluated using precision–recall
metrics and cost-based decision frameworks rather than standard accuracy.

---

## Dataset

- **Source**: Kaggle — Credit Card Fraud Detection Dataset  
- **Size**: ~1.85 million transactions  
- **Fraud rate**: ~0.52%  
- **Target variable**: `is_fraud` (binary)  

The dataset contains transactional, temporal, geographic, and demographic
features. No explicit personally identifiable information (PII) is used.

---

## Methodology Overview

### Data Analysis
- Schema inspection and data type validation
- Missing value and duplicate checks
- Time-based inspection to avoid target leakage
- Imbalance-aware exploratory analysis

### Models Evaluated
- Baseline:
  - DummyClassifier (most frequent)
  - Logistic Regression (weighted & unweighted)
- Classical:
  - Linear SVM (class-weighted)
  - Random Forest (class-weighted)
- Advanced:
  - LightGBM with Random Undersampling + SMOTE (training only)

### Evaluation Metrics
- Precision–Recall AUC (primary metric)
- Recall at fixed precision
- Confusion matrices
- Cost-based expected loss

### Decision Optimization
- Explicit cost model for FP vs FN
- Threshold sweep and cost minimization
- Final operating point selection

---

## Key Results

- **Best model**: LightGBM + SMOTE  
- **PR-AUC**: 0.845  
- **Recall @ 90% precision**: ~0.70  
- **Cost-optimized threshold**: 0.30  
- **Fraud recall at optimal threshold**: ~94%

These results demonstrate a substantial improvement over linear baselines and
random forests, particularly under cost-sensitive evaluation.

---

---

## Reproducibility Notes

- Fixed random seeds where applicable
- SMOTE and undersampling applied **only to training data**
- Preprocessing pipeline saved alongside model
- Model artifacts stored for reuse and inference

---

## Disclaimer

This project is intended for educational and research purposes. Model outputs
should not be used as standalone fraud decisions without human oversight and
continuous monitoring.