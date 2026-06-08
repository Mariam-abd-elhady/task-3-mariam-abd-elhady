# task-3-mariam-abd-elhady
# 💰 Adult Income Prediction & Analysis

## Project Overview
This project focuses on analyzing demographic and employment data to predict whether an individual's annual income exceeds $50,000 using machine learning techniques. The dataset contains various features such as age, education, occupation, workclass, capital gains, and other socio-economic factors that influence income levels.

## Dataset
The `adult.csv` dataset was used, which is based on the UCI Adult Census Income dataset. The data includes:
- Age information
- Workclass (Private, Self-emp, Government, etc.)
- Education level and education number
- Marital status
- Occupation type
- Relationship status
- Race and sex
- Capital gain and capital loss
- Hours worked per week
- Native country

## Data Processing Steps
1. Handling missing values (converting '?' to NaN and dropping rows)
2. Removing duplicate records
3. Encoding categorical variables using OneHotEncoder and LabelEncoder
4. Feature scaling using MinMaxScaler and StandardScaler
5. Handling class imbalance using SMOTE (Synthetic Minority Over-sampling Technique)
6. Splitting data into training (80%) and testing (20%) sets

## Machine Learning Models Used
The following classification models were implemented and evaluated:
- GaussianNB, ComplementNB, MultinomialNB, BernoulliNB
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Extra Trees
- AdaBoost
- Gradient Boosting
- Hist Gradient Boosting
- XGBoost
- CatBoost
- LightGBM

## Evaluation Metrics
The models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Results

| Model | Accuracy | Precision | Recall | F1-Score |
|-------|----------|-----------|--------|-----------|
| LightGBM | ~86.58% | 0.82 | 0.83 | 0.82 |
| XGBoost | ~86.58% | 0.82 | 0.82 | 0.82 |
| Hist Gradient Boosting | ~86.46% | 0.82 | 0.83 | 0.82 |
| CatBoost | ~86.48% | 0.82 | 0.82 | 0.82 |
| Gradient Boosting | ~84.72% | 0.79 | 0.82 | 0.81 |
| Random Forest | ~84.06% | 0.79 | 0.78 | 0.78 |
| Logistic Regression | ~80.74% | 0.76 | 0.82 | 0.77 |

## Key Insights
The high-performing models (LightGBM, XGBoost, CatBoost, and Hist Gradient Boosting) showed excellent predictive capability for income prediction, achieving approximately **86.5% accuracy**. Education level showed strong positive correlation with higher income. SMOTE effectively handled the class imbalance between low and high-income categories.

## Requirements
- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- imbalanced-learn
- xgboost
- lightgbm
- catboost

## Author
Mariam abd-elhady
