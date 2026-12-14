# Housing Price Prediction Using Machine Learning

## Project Overview

This project focuses on predicting median house prices using Machine Learning regression algorithms.

The project demonstrates a complete Machine Learning workflow, including Exploratory Data Analysis (EDA), data preprocessing, feature engineering, model training, evaluation, hyperparameter tuning, and model deployment preparation.

The California Housing dataset is used to train and evaluate multiple regression models.

## Objectives

- Analyze housing data using Exploratory Data Analysis.
- Handle missing values and preprocess numerical and categorical features.
- Train multiple Machine Learning regression models.
- Compare models using MAE, MSE, RMSE, and R² Score.
- Identify important features influencing housing prices.
- Perform hyperparameter tuning using cross-validation.
- Save and load the trained model for future predictions.

## Dataset

**Dataset:** California Housing Dataset

Features include:

- Longitude
- Latitude
- Housing Median Age
- Total Rooms
- Total Bedrooms
- Population
- Households
- Median Income
- Ocean Proximity

**Target Variable:** Median House Value

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook
- Visual Studio Code

## Machine Learning Workflow

1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Data Visualization
4. Missing Value Handling
5. Feature Engineering
6. Numerical and Categorical Data Preprocessing
7. Train-Test Split
8. Model Training
9. Model Evaluation
10. Model Comparison
11. Feature Importance Analysis
12. Hyperparameter Tuning
13. Model Saving and Loading
14. House Price Prediction

## Models Implemented

- Linear Regression
- Ridge Regression
- Lasso Regression
- Random Forest Regressor
- Gradient Boosting Regressor

## Model Performance

The following results were obtained on the test dataset.

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 49867.13 | 68764.32 | 0.6433 |
| Ridge Regression | 49882.85 | 68782.02 | 0.6431 |
| Lasso Regression | 49867.13 | 68764.32 | 0.6433 |
| Random Forest | 32424.47 | 49969.46 | 0.8116 |
| Gradient Boosting | 38991.45 | 56044.72 | 0.7630 |

## Best Performing Model

**Random Forest Regressor**

- MAE: 32,424.47
- RMSE: 49,969.46
- R² Score: 0.8116

The Random Forest Regressor achieved the best performance among the evaluated models, with the highest R² score and the lowest prediction errors.

## Feature Importance Analysis

The Random Forest model identified the following important features:

| Feature | Importance |
|---|---:|
| Median Income | 0.4855 |
| Ocean Proximity - Inland | 0.1441 |
| Longitude | 0.1077 |
| Latitude | 0.1007 |
| Housing Median Age | 0.0521 |
| Population | 0.0313 |
| Total Rooms | 0.0245 |
| Total Bedrooms | 0.0222 |
| Households | 0.0202 |

Median Income was the most influential feature in predicting housing prices.

## Hyperparameter Tuning

RandomizedSearchCV was used to optimize the Random Forest model using cross-validation.

The best parameters obtained were:

- n_estimators: 200
- max_depth: 20
- min_samples_split: 2
- min_samples_leaf: 1
- max_features: 1.0

The tuned model achieved an RMSE of approximately 49,981.48 and an R² Score of 0.8115.

The tuned model did not significantly improve upon the original Random Forest model.

## Model Saving and Loading

The trained model and preprocessing pipeline were saved using Joblib.

Saved files:

- `models/random_forest_model.pkl`
- `models/preprocessing_pipeline.pkl`

These files can be reused for future housing price predictions without retraining the model.

## Sample Predictions

Sample Actual House Values:

```python
[127600., 500001., 63900., 66400., 286200.]
```

Sample Predicted House Values:

```python
[149014., 329593.06, 65166., 82831., 277123.07]
```

## Key Learnings

- Exploratory Data Analysis and visualization
- Data preprocessing using Scikit-learn pipelines
- Missing value imputation and feature engineering
- Training and evaluating regression models
- Comparing models using multiple performance metrics
- Feature importance analysis
- Hyperparameter tuning using cross-validation
- Saving and loading trained Machine Learning models

## Conclusion

This project demonstrates a complete Machine Learning regression workflow for housing price prediction.

Among the evaluated models, the original Random Forest Regressor achieved the best test performance with an R² Score of 0.8116.

The project highlights the importance of data preprocessing, model comparison, feature analysis, and evaluation in building effective Machine Learning solutions.

## Project Structure

```text
Datheon-ML-Data-Science-Internship/
│
├── DATA/
│   ├── housing.csv
│   └── iris.csv
│
├── notebooks/
│   ├── Housing_Price_Prediction.ipynb
│   ├── Iris_Classification.ipynb
│   └── models/
│       ├── random_forest_model.pkl
│       └── preprocessing_pipeline.pkl
│
├── README.md
├── HOUSING_README.md
└── .gitignore
```

---

**Author:** Malhari Gaikwad

**Project:** Data Science Internship

**Domain:** Machine Learning | Regression | Data Science
