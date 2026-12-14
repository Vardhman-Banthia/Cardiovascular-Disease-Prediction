# Project Methodology

## Project Title

Cardiovascular Disease Prediction Using Machine Learning

## Objective

Develop and comparatively evaluate machine learning classifiers for cardiovascular disease classification.

## Dataset

- Original records: 70,000
- Cleaned records: 68,610
- Removed records: 1,390
- Training records: 54,891
- Testing records: 13,719

## Data Preprocessing

- Missing value analysis
- Duplicate record removal
- Numerical screening
- Categorical feature validation
- Removal of unnecessary identifiers

## Feature Engineering

- Age conversion from days to years
- Body Mass Index (BMI)
- Pulse Pressure
- Mean Arterial Pressure

## Feature Configurations

- Baseline: 11 features
- Fully Engineered: 14 features
- BMI Enhanced: 12 features
- Compact: 10 features

## Exploratory Data Analysis

- Statistical analysis
- Feature distribution analysis
- Target class distribution
- Disease prevalence comparisons
- Pearson correlation
- Spearman correlation
- Variance Inflation Factor analysis

## Machine Learning Algorithms

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. K-Nearest Neighbors
5. Support Vector Machine

## Experimental Configuration

- Group-aware dataset splitting
- Approximately 80% training and 20% testing
- Five-fold group-aware cross-validation
- Four feature configurations
- Twenty initial model configurations
- Accuracy-based model selection

## Hyperparameter Optimization

- Grid Search
- Randomized Search
- 115 candidate configurations
- 575 cross-validation fits

## Final Model

- Algorithm: Random Forest
- Feature set: BMI Enhanced
- Number of features: 12
- CV accuracy: 73.4273%
- Test accuracy: 73.8465%
- ROC-AUC: 0.8039
- F1-score: 0.7212

The final model was selected using cross-validation accuracy before held-out testing.

## Prediction System

- Interactive Jupyter Notebook interface
- Numerical input validation
- Categorical input validation
- Automatic BMI calculation
- Feature vector construction
- Disease class prediction
- Uncalibrated classification scores

## Reproducibility

The trained model and metadata are saved using Joblib and JSON.

## Limitations

- Single-dataset evaluation
- Internal held-out testing only
- Exploratory analysis before final dataset splitting
- No external clinical validation
- Uncalibrated classification scores

## Intended Use

Educational machine learning experimentation only.

Not intended for clinical diagnosis or treatment decisions.