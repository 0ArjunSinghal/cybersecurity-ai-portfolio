# PhishGuard AI — Phishing URL Classification

**Status: Planned.** This is a project specification, not a completed or deployed phishing detector.

## Objective

Develop an explainable machine-learning workflow that classifies URLs using lexical and structural features, then evaluates how reliably the model distinguishes benign and phishing examples.

## Planned workflow

1. Select a responsibly sourced dataset and review its licence and collection date.
2. Normalize and validate URL records without visiting suspicious destinations.
3. Extract features such as URL length, hostname length, subdomain count, path length, digit count, and selected character counts.
4. Establish a baseline classifier.
5. Evaluate precision, recall, F1-score, confusion matrix, and false-positive rate.
6. Inspect errors and document dataset limitations and likely concept drift.

## Proposed stack

Python, pandas, NumPy, scikit-learn, pytest, and Jupyter notebooks for exploration.

## Intended structure

```text
phishguard-ai/
├── data/                 # Dataset instructions; do not commit sensitive data
├── notebooks/
├── src/
│   ├── url_features.py
│   ├── preprocessing.py
│   ├── train.py
│   └── evaluate.py
├── tests/
├── reports/
└── requirements.txt
```

## Limitations

A URL classifier is a risk-assessment aid, not a guarantee that a site is safe or malicious. Performance depends on dataset quality, age, class balance, and how well evaluation data represents new campaigns. The tool should not automatically visit or execute suspicious URLs.

## Milestones

- [ ] Dataset and licence documented
- [ ] Feature extraction with unit tests
- [ ] Baseline model
- [ ] Robust evaluation and error analysis
- [ ] CLI prediction interface
- [ ] Demo and model card
