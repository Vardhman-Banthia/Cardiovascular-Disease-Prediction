# Final Project Summary

## Project

Cardiovascular Disease Prediction Using Machine Learning

## Developer

Vardhman Banthia

## Dataset

Original observations: 70,000

Cleaned observations: 68,610

Training observations: 54,891

Testing observations: 13,719

## Experimental Results

| Algorithm | Original CV Accuracy | Optimized CV Accuracy | Test Accuracy | ROC-AUC |
|---|---:|---:|---:|---:|
| Random Forest | 71.2394% | 73.4273% | 73.8465% | 0.8039 |
| Support Vector Machine | 73.2470% | 73.2488% | 73.6861% | 0.7907 |
| K-Nearest Neighbors | 69.8402% | 72.9391% | 73.2196% | 0.7982 |
| Logistic Regression | 72.7205% | 72.7205% | 72.9791% | 0.7935 |
| Decision Tree | 63.4622% | 72.9136% | 72.9426% | 0.7945 |


## Final Model

Random Forest with 200 estimators and 12 input features.

Cross-validation accuracy:
73.4273%

Held-out test accuracy:
73.8465%

ROC-AUC:
0.8039

F1-score:
0.7212

## Major Findings

- Hyperparameter optimization improved the observed
  cross-validation accuracy of four classifiers.

- Decision Tree achieved the largest accuracy improvement.

- Random Forest achieved the highest observed
  cross-validation and held-out testing accuracy.

- Blood pressure, age, cholesterol and BMI were the
  leading features in the final Random Forest model.

## Prediction System

The interactive Jupyter Notebook prediction system
was implemented and validated successfully.

## Model Persistence

The final model was saved and successfully reloaded
with identical classification outputs.

## Conclusion

The project demonstrates an end-to-end machine learning
workflow for cardiovascular disease classification.

The results support further educational experimentation
and research but do not establish clinical suitability.

## Future Work

External validation, calibration, explainability,
fairness analysis and sensitivity-oriented evaluation.
