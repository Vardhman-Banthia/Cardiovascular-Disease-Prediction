# Cardiovascular Disease Prediction Using Machine Learning

![Python](https://img.shields.io/badge/Python-3.11-blue)
![ML](https://img.shields.io/badge/Machine-Learning-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-1.5.2-blue)

## Project Overview

An end-to-end machine learning system for cardiovascular disease classification.

The project is implemented entirely within Jupyter Notebook.

## Project Objectives

- Analyze cardiovascular disease data.
- Perform data cleaning and preprocessing.
- Investigate relationships between features.
- Compare five machine learning classifiers.
- Optimize model hyperparameters.
- Develop an interactive prediction system.
- Save and validate the final trained model.

## Key Features

- Data cleaning and preprocessing
- Exploratory data analysis
- Statistical analysis
- Pearson and Spearman correlation
- Multicollinearity analysis
- Feature engineering
- Group-aware cross-validation
- Hyperparameter optimization
- Comparative model evaluation
- Random Forest feature importance
- Interactive prediction system
- Automatic BMI calculation
- Input validation
- Model persistence

## Dataset Information

| Parameter | Value |
|---|---:|
| Original observations | 70,000 |
| Cleaned observations | 68,610 |
| Removed observations | 1,390 |
| Training observations | 54,891 |
| Testing observations | 13,719 |
| Original columns | 13 |
| Engineered input features | 14 |
| Final model features | 12 |

The dataset is expected as cardio_train.csv.
Verify dataset redistribution permissions before publication.

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Joblib

## Machine Learning Algorithms

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. K-Nearest Neighbors
5. Support Vector Machine

## Project Methodology

1. Project setup
2. Dataset loading
3. Dataset understanding
4. Data cleaning and preprocessing
5. Feature engineering
6. Exploratory data analysis
7. Correlation and multicollinearity analysis
8. Dataset preparation and splitting
9. Machine learning model training
10. Model evaluation
11. Hyperparameter optimization
12. Final model and prediction system
13. Conclusion and documentation

## Feature Engineering

- Age in years
- Body Mass Index (BMI)
- Pulse pressure
- Mean arterial pressure

## Feature Configurations

- Baseline
- Fully Engineered
- BMI Enhanced
- Compact

## Experimental Configuration

| Parameter | Value |
|---|---:|
| Machine learning algorithms | 5 |
| Feature configurations | 4 |
| Initial model configurations | 20 |
| Cross-validation folds | 5 |
| Hyperparameter candidates | 115 |
| Hyperparameter CV fits | 575 |
| Random state | 42 |

## Final Model Comparison

| Algorithm | Original CV Accuracy | Optimized CV Accuracy | Test Accuracy | ROC-AUC |
|---|---:|---:|---:|---:|
| Random Forest | 71.2394% | 73.4273% | 73.8465% | 0.8039 |
| Support Vector Machine | 73.2470% | 73.2488% | 73.6861% | 0.7907 |
| K-Nearest Neighbors | 69.8402% | 72.9391% | 73.2196% | 0.7982 |
| Logistic Regression | 72.7205% | 72.7205% | 72.9791% | 0.7935 |
| Decision Tree | 63.4622% | 72.9136% | 72.9426% | 0.7945 |


## Selected Final Model

Random Forest was selected using cross-validation accuracy before held-out testing.

| Metric | Value |
|---|---:|
| Algorithm | Random Forest |
| Feature set | BMI Enhanced |
| Input features | 12 |
| CV accuracy | 73.4273% |
| Test accuracy | 73.8465% |
| Precision | 0.7590 |
| Recall | 0.6870 |
| Specificity | 0.7883 |
| F1-score | 0.7212 |
| ROC-AUC | 0.8039 |
| Balanced accuracy | 0.7377 |
| Average precision | 0.7792 |
| MCC | 0.4782 |
| Cohen Kappa | 0.4761 |

## Selected Hyperparameters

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


## Final Confusion Matrix

| Classification | Count |
|---|---:|
| True negatives | 5490 |
| False positives | 1474 |
| False negatives | 2114 |
| True positives | 4641 |

## Feature Importance

| Rank | Feature | Importance |
|---:|---|---:|
| 1 | ap_hi | 40.1370% |
| 2 | ap_lo | 16.2730% |
| 3 | age_years | 16.1094% |
| 4 | cholesterol | 8.2021% |
| 5 | bmi | 7.2357% |
| 6 | weight | 5.2416% |
| 7 | height | 3.6047% |
| 8 | gluc | 1.0957% |
| 9 | active | 0.8252% |
| 10 | gender | 0.6450% |
| 11 | smoke | 0.3975% |
| 12 | alco | 0.2331% |


Feature importance represents predictive contribution, not medical causation.

## Installation

Create a Python 3.11 virtual environment:

    python -m venv venv

Activate the environment on Windows:

    venv\Scripts\activate

Install the required packages:

    pip install -r requirements.txt
    pip install notebook

Register the Jupyter kernel:

    python -m ipykernel install --user --name cardio_ml --display-name "Python (Cardio ML)"

Launch Jupyter Notebook:

    jupyter notebook

## Usage

1. Place cardio_train.csv in the project directory.
2. Open Cardiovascular_Disease_Prediction.ipynb.
3. Select the Python (Cardio ML) kernel.
4. Execute the notebook cells sequentially.
5. Review the experimental results.
6. Execute the interactive prediction system.
7. Enter synthetic input measurements.
8. Review the classification output.

## Prediction System

The prediction system accepts the following inputs:

- Age in years
- Dataset gender code
- Height in centimeters
- Weight in kilograms
- Systolic blood pressure
- Diastolic blood pressure
- Cholesterol category
- Glucose category
- Smoking indicator
- Alcohol consumption indicator
- Physical activity indicator

BMI is calculated automatically.

The system produces a predicted class and uncalibrated model scores.

## Loading the Saved Model

    import joblib

    bundle = joblib.load(
        "models/final/cardiovascular_disease_prediction.joblib"
    )

    model = bundle["pipeline"]
    features = bundle["features"]

Only load Joblib files from trusted sources.

## Project Structure

    Cardiovascular-Disease-Prediction/
        Cardiovascular_Disease_Prediction.ipynb
        cardio_train.csv
        README.md
        requirements.txt
        .gitignore
        documentation/
            METHODOLOGY.md
            MODEL_CARD.md
            PROJECT_SUMMARY.md
            dataset_dictionary.csv
            environment.json
        models/
            initial/
            optimized/
            final/
        results/
            model_evaluation/
            hyperparameter_optimization/
            final_evaluation/
            project_summary/

## Validation Results

| Validation | Result |
|---|---|
| Phase 11 validation | 24/24 passed |
| Phase 12 validation | 23/23 passed |
| Metric consistency | 25/25 passed |
| Prediction system | 8/8 passed |
| Invalid input handling | 11/11 passed |
| Prediction consistency | 100/100 matched |
| Model reload verification | Passed |

## Major Findings

- Random Forest achieved the highest observed accuracy.
- Decision Tree achieved the largest optimization improvement.
- Systolic blood pressure was the most important model feature.
- The interactive prediction system was validated.
- The saved model reproduced its original predictions.

## Limitations

- Single-dataset evaluation.
- Internal held-out testing only.
- Exploratory analysis conducted before final splitting.
- No external clinical validation.
- Uncalibrated classification scores.
- False-positive and false-negative predictions.
- Limited clinical attributes.
- No formal demographic fairness evaluation.
- Disease classification rather than future disease prediction.

## Future Scope

- External dataset validation
- SHAP and LIME explainability
- XGBoost, LightGBM and CatBoost
- Probability calibration
- Cost-sensitive learning
- Additional clinical features
- Demographic fairness evaluation
- Nested cross-validation
- Longitudinal cardiovascular risk modeling

## Conclusion

The project demonstrates a comprehensive machine learning workflow.

The optimized Random Forest classifier was selected as the final model.

The interactive prediction system and model persistence were successfully validated.

## Disclaimer

This project is intended for educational and research purposes only.

It is not a medical diagnostic system.

Model scores are not clinically validated disease risk estimates.

## Developer

**Vardhman Banthia**

M.Tech - Artificial Intelligence and Machine Learning

## Results and Visualizations

### Complete Model Comparison

![Complete Model Comparison](results/project_summary/complete_model_comparison.png)

### Cv Vs Test Accuracy

![Cv Vs Test Accuracy](results/final_evaluation/figures/cv_vs_test_accuracy.png)

### Final Confusion Matrices

![Final Confusion Matrices](results/final_evaluation/figures/final_confusion_matrices.png)

### Final Precision Recall Curves

![Final Precision Recall Curves](results/final_evaluation/figures/final_precision_recall_curves.png)

### Final Roc Curves

![Final Roc Curves](results/final_evaluation/figures/final_roc_curves.png)

### Random Forest Confusion Matrix

![Random Forest Confusion Matrix](results/final_evaluation/figures/random_forest_confusion_matrix.png)

### Random Forest Feature Importance

![Random Forest Feature Importance](results/final_evaluation/figures/random_forest_feature_importance.png)
