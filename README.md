# airline-analysis
This project is a prototype for the IntelliGen Scenario that trains Classification, K-Means clustering, SHAP explainability, and Optuna tuning to group customers into flying groups, explain the services which most drive unhappiness and tune model performance from the airline passenger survey data.

## Features
**Classification:** Logistic Regression as a baseline vs Random Forest predicting on 'Satisfied' vs 'Neutral / Dissatisfied '

**Clustering:** K-Means clustering to identify and group different passenger profiles

**Explainable AI:** SHAP for feature importance and a breakdown of a single passenger prediction

**Hyperparameter tuning (Advanced Feature):** Optuna Automated Bayesian hyperparameter tuning for Random Forest

## Dataset
Download 'train.csv' and 'test.csv' from Kaggle: https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction/data

## How to run:

### Google Colab:
1) Open 'AirlineAnalysis.ipynb' and click **Open in Colab**
2) Click **Runtime - Run all**

### Terminal
1) Install requirements in 'requirements.txt' 
2) Run **python AirlineAnalysis.py**
