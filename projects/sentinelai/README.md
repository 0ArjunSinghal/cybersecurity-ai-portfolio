# SentinelAI — Network Intrusion Detection Research Prototype

**Status: Planned.** This document defines the intended scope. It is not a claim that a working product or trained model already exists.

## Objective

Build a reproducible defensive machine-learning workflow that analyses labelled network-flow records and classifies potentially malicious activity. The first milestone is a trustworthy baseline, not a production-grade detection claim.

## Planned workflow

1. Select a documented dataset and review its licence.
2. Validate schema, missing values, duplicates, and class distribution.
3. Define a split strategy that avoids leakage.
4. Train a simple baseline before exploring more complex models.
5. Evaluate precision, recall, F1-score, confusion matrix, and false-positive behaviour.
6. Record experiment settings, dependencies, and limitations.

## Proposed stack

Python, pandas, NumPy, scikit-learn, Matplotlib, pytest; PyTorch may be evaluated after a reliable baseline.

## Intended structure

```text
sentinelai/
├── data/                 # Dataset instructions; raw data is not committed
├── notebooks/
├── src/
│   ├── data_validation.py
│   ├── preprocessing.py
│   ├── train.py
│   └── evaluate.py
├── tests/
├── reports/
└── requirements.txt
```

## Evaluation rules

Accuracy alone is not sufficient for intrusion detection. Report class-wise precision and recall, macro-F1, confusion matrix, and false-positive behaviour. Fit preprocessing only on training data. Document any limitations caused by class imbalance, dataset age, or distribution shift.

## Milestones

- [ ] Dataset selection and licence review
- [ ] Data validation and exploratory analysis
- [ ] Leakage-safe baseline
- [ ] Evaluation report and error analysis
- [ ] Reproducible command-line workflow
- [ ] Demo and limitations documentation

## Safety

For defensive analysis of datasets and telemetry the operator is authorised to inspect. No stealth, persistence, credential theft, or unauthorised access functionality is in scope.
