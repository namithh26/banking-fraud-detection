# Banking Fraud Detection & Risk Analytics

## Problem Statement
The goal of this project is to build a Machine Learning model capable of classifying banking transactions as either fraudulent or legitimate. Fraud detection is important because it helps organizations identify and prevent unauthorized or deceptive activities that can cause financial, operational, and reputational damage.

## Dataset
- Source: Kaggle
- Rows: 10,000
- Columns: 20
- Target Variable: fraud_flag : True - Fraudulent transaction   
                                False - Legitimate transaction

## Tools & Libraries
- VS code IDE
- python 3
- Libraries - pandas
              Numpy
              Matplotlib
              Seaborn
              scikit-learn

## Approach
1. Understanding the Data Set
2. Exploratory Data Analysis (EDA)
3. Feature Analysis
4. Model building

## Key Findings
- Anomaly score is the strongest predictor with correlation value of 0.67 all other features showed near zero correlations. 
- Class imbalance exists - 87.49 percent legitimate transactions exists and 12.51 percent fraudulent transactions exist.
- Generated is_night, amount_to_balance_ratio and failure_rate features and tested them with graphical methods such as histogram, boxplot to understand the underlying patterns and relations.
- The model was giving too much importance to large numbers this was solved by scaling the data.

## Model Performance
- Algorithm: Logistic Regression
- Recall: 94 %
- Accuracy: 93 %
- Precision: 63 %
## How to Run
1. Clone this repository
2. Install requirements
3. Run fraud_analysis.ipynb