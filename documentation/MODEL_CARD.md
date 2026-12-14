# Final Model Card

## Model Details

- Model: Random Forest
- Framework: Scikit-learn
- Feature configuration: BMI Enhanced
- Input features: 12
- Training observations: 54,891
- Testing observations: 13,719
- Random state: 42

## Input Features

- age_years
- gender
- height
- weight
- ap_hi
- ap_lo
- cholesterol
- gluc
- smoke
- alco
- active
- bmi

## Hyperparameters

| Hyperparameter | Value |
|---|---|
| bootstrap | True |
| ccp_alpha | 0.0 |
| class_weight | None |
| criterion | entropy |
| max_depth | 16 |
| max_features | sqrt |
| max_leaf_nodes | None |
| max_samples | None |
| min_impurity_decrease | 0.0 |
| min_samples_leaf | 20 |
| min_samples_split | 5 |
| min_weight_fraction_leaf | 0.0 |
| monotonic_cst | None |
| n_estimators | 200 |
| n_jobs | -1 |
| oob_score | False |
| random_state | 42 |
| verbose | 0 |
| warm_start | False |

## Evaluation Metrics

| Metric | Value |
|---|---:|
| Cross-validation accuracy | 73.4273% |
| Held-out test accuracy | 73.8465% |
| Precision | 0.758953 |
| Recall | 0.687047 |
| Specificity | 0.788340 |
| F1-score | 0.721212 |
| ROC-AUC | 0.803863 |
| Balanced Accuracy | 0.737693 |
| Average Precision | 0.779229 |
| MCC | 0.478156 |
| Cohen Kappa | 0.476063 |

## Confusion Matrix

| Classification | Count |
|---|---:|
| True negatives | 5490 |
| False positives | 1474 |
| False negatives | 2114 |
| True positives | 4641 |

## Feature Importance

| Rank | Feature | Importance (%) |
|---:|---|---:|
| 1 | ap_hi | 40.1370 |
| 2 | ap_lo | 16.2730 |
| 3 | age_years | 16.1094 |
| 4 | cholesterol | 8.2021 |
| 5 | bmi | 7.2357 |
| 6 | weight | 5.2416 |
| 7 | height | 3.6047 |
| 8 | gluc | 1.0957 |
| 9 | active | 0.8252 |
| 10 | gender | 0.6450 |
| 11 | smoke | 0.3975 |
| 12 | alco | 0.2331 |

Feature importance represents model-specific predictive contribution, not medical causation.

## Intended Use

- Educational demonstration
- Machine learning research
- Comparative classification experiments

## Out-of-Scope Use

- Clinical diagnosis
- Medical treatment decisions
- Clinically validated disease risk estimation

## Limitations

- Internal held-out dataset evaluation only
- No external clinical validation
- Uncalibrated model scores
- False-positive and false-negative predictions
- No formal demographic fairness evaluation
- Disease classification rather than future disease onset prediction

## Model Persistence

- Model: models/final/cardiovascular_disease_prediction.joblib
- Metadata: models/final/final_model_metadata.json
- Model reload verification: PASSED

## Developer

Vardhman Banthia