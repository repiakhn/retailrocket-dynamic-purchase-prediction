# Retailrocket — Dynamic Purchase Intent Prediction

Dynamic prediction of purchase probability from e-commerce clickstream data.

## Project Overview

This project aims to predict the probability of making a purchase during an e-commerce session and dynamically update the prediction as new user interactions become available.

## Research Question

How does the amount of available behavioral information affect prediction quality, coverage, and timeliness?

The project explores the trade-off between making early predictions and collecting more information about user behavior.

## Dataset

[Retailrocket E-commerce Dataset](https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset)

The dataset contains real e-commerce interaction data collected over 4.5 months, including product views, cart additions, transactions, item properties, and category hierarchy.

- 2.76 million raw events
- 1.41 million unique visitors
- 2.69 million prediction snapshots after preprocessing

## Methodology

### [01 — Data Audit](notebooks/01_data_audit.ipynb)

- Data quality assessment
- Analysis of missing values, duplicates and timestamps
- Exploration of event and transaction structure

### [02 — Sessionization and Target](notebooks/02_sessionization_and_target.ipynb)

- User session reconstruction using a 30-minute inactivity threshold
- Selection of eligible pre-purchase events
- Construction of a binary target indicating a future purchase within the same session

### [03 — EDA and Feature Engineering](notebooks/03_eda_and_feature_engineering.ipynb)

- Analysis of purchase patterns at different session stages
- Exploration of user history, item history and temporal patterns
- Construction and preliminary selection of 16 features

### [04 — Temporal Validation and Model Selection](notebooks/04_temporal_validation_and_model_selection.ipynb)

- Chronological train/validation/test split
- Comparison of Dummy, Logistic Regression and CatBoost models
- Categorical feature ablation and hyperparameter tuning
- Probability calibration experiments
- Final model selection

### [05 — Final Model Evaluation](notebooks/05_final_model_evaluation.ipynb)

- Evaluation on the later test period
- Stage-specific prediction quality and positive coverage analysis
- Comparison of predictions within matched sessions
- Prediction dynamics and timeliness analysis
- Comparison of single-event and cumulative detection strategies

## Key Results

### Final Model

CatBoost with 14 features, Ordered boosting, depth of 4 and learning rate of 0.1.

| Test Metric | Value |
|---|---:|
| ROC-AUC | 0.8809 |
| Average Precision | 0.2640 |
| Log Loss | 0.0767 |
| Brier Score | 0.0186 |
| Brier Skill Score | 0.1467 |
| ECE | 0.0019 |

### Dynamic Prediction

On matched sessions, ROC-AUC increases from **0.7231 to 0.8480** between the first and second events.

At the second event, **86.16% of positive sessions** remain available for prediction.

### Buyer Detection

Detection strategies are compared on the same test sessions using a fixed probability threshold selected on Validation.

| Metric | First Event | First Two Events | All Eligible Events |
|---|---:|---:|---:|
| True Positives | 582 | 1,615 | 2,347 |
| False Positives | 3,258 | 6,471 | 8,415 |
| Recall | 21.95% | 60.92% | 88.53% |
| Precision | 15.16% | 19.97% | 21.81% |
| F1-score | 0.1793 | 0.3008 | 0.3500 |

The second prediction detects 1,033 additional buyers, with a median lead time of 4.47 minutes before purchase.

## Conclusion

Dynamic prediction updates improve buyer detection while preserving opportunities for early intervention.

The largest improvement occurs at the second event, but later updates continue to provide additional value.

Scoring all eligible events until the first alert or session end achieves the highest F1 among the tested strategies at the selected threshold.

A five-event limit provides an alternative when prediction costs are important, retaining 96.7% of the highest observed F1 with 5.0% fewer prediction calls.

## Limitations

- Exploratory data analysis uses the full observation period.
- The preferred detection strategy requires independent validation.
- Detection strategies are compared at a fixed threshold, not an equal intervention budget.
- Business-specific costs and the causal effect of interventions are not evaluated.

## Tools

Python, Pandas, NumPy, Scikit-learn, CatBoost, Matplotlib, Seaborn, KaggleHub, PyArrow, Git.

## Project Status

Completed — exploratory analysis, model development and evaluation.
