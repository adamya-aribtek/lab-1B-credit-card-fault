# LAB 1B Report — Credit Card Fraud Detection

## 1. Objective
The objective of this lab is to design and evaluate a fraud detection system under
extreme class imbalance. The task prioritizes correct metric selection, advanced
modeling techniques, and cost-sensitive decision-making suitable for real-world
deployment.

---

## 2. Dataset
- Source: Kaggle Credit Card Fraud Detection Dataset
- Size: ~1.85 million transactions
- Fraud prevalence: ~0.52%
- Target variable: `is_fraud`
- Data includes transactional, temporal, and geographic attributes

---

## 3. Methodology

### Data Quality & Analysis
- Verified absence of missing values and duplicates
- Conducted imbalance-aware EDA
- Explicit leakage checks using time-based reasoning

### Models Evaluated
- DummyClassifier
- Logistic Regression (weighted & unweighted)
- Linear SVM
- Random Forest
- LightGBM with undersampling and SMOTE

### Evaluation Metrics
- Precision–Recall AUC (primary)
- Recall at fixed precision
- Confusion matrices
- Cost-based expected loss

---

## 4. Results

| Model | PR-AUC | Recall @ 90% Precision |
|---|---|---|
| Dummy | 0.0039 | 0.000 |
| Logistic Regression | 0.1648 | 0.000 |
| Random Forest | 0.6201 | 0.337 |
| LightGBM + SMOTE | **0.8452** | **0.695** |

LightGBM with imbalance-aware sampling significantly outperforms all baselines.

---

## 5. Cost Model & Threshold Selection
An explicit cost model was defined assigning a substantially higher cost to missed
fraud than to false positives. Threshold optimization identified an operating
point of 0.30, achieving approximately 94% fraud recall and a substantial
reduction in expected economic loss compared to default thresholds.

---

## 6. Segment Analysis
Model performance was evaluated across transaction categories, time segments,
demographics, and geography. Performance remained stable across segments, with
higher recall observed in high-risk groups, consistent with fraud patterns.

---

## 7. Risks and Ethical Considerations
- False positives may inconvenience customers
- Thresholds must be adjusted based on business tolerance
- Continuous monitoring is required to handle concept drift

---

## 8. Conclusion
This work demonstrates that effective fraud detection requires imbalance-aware
modeling, appropriate evaluation metrics, and explicit cost-sensitive decision
frameworks. LightGBM combined with SMOTE and cost-based thresholding provides a
robust and practically deployable solution.