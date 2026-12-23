# ML Problem Framing Memo

## Project Title
Customer Churn Prediction Using Machine Learning

## 1. Problem Statement
Companies lose customers when people stop using their services. This is called customer churn.

The goal of this project is to predict whether a customer is likely to leave a company.

## 2. Decision
The company can use predictions to identify customers who may need additional support or retention offers.

## 3. Prediction Target
Predict whether a customer will churn or not churn.

## 4. Unit of Observation
One row represents one customer.

## 5. Action Window
The company can review predictions monthly and take action before customers leave.

## 6. Non-ML Baseline
Before using machine learning, the company can use simple rules based on customer complaints, payment delays and service usage.

## 7. ML Model
A basic Logistic Regression classification model will be used as the initial baseline.

## 8. Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score

False positives may waste retention resources. False negatives may cause the company to lose customers.

## 9. Human Review
Employees should review high-risk predictions before taking action.

## 10. Responsible Use
Customer information should be protected. Predictions should not be used to unfairly discriminate against customers.
