# Customer Churn Prediction Using Logistic Regression

## Project Overview
This project focuses on predicting customer churn using Machine Learning. It uses the Telco Customer Churn dataset to identify whether customers will continue using a service or leave the company. Logistic Regression is used as the classification algorithm to predict customer behavior.

## Dataset Description
The dataset contains 7,043 customer records and 21 columns. It includes customer details, service information, contract types, monthly charges, total charges, and churn status.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Project Steps

1. **Load Dataset:** Import the Telco Customer Churn dataset using Pandas.
2. **Display Records:** Display the first five records and examine dataset information.
3. **Feature Selection:** Select tenure, MonthlyCharges, TotalCharges, Contract, and InternetService as input features.
4. **Target Selection:** Select Churn as the target variable.
5. **Data Preprocessing:** Handle missing values and convert categorical data into numerical values using One-Hot Encoding.
6. **Data Splitting:** Divide the dataset into 80% training data and 20% testing data.
7. **Model Training:** Train the Logistic Regression model using training data.
8. **Prediction:** Predict whether customers will churn (Yes) or stay (No).
9. **Accuracy Evaluation:** Calculate the model accuracy using accuracy_score.

## Model Used
**Logistic Regression** is a supervised Machine Learning classification algorithm used to predict customer churn based on selected customer features.

## Result
The Logistic Regression model achieved an accuracy of approximately **80.41%** on the test dataset.

## Conclusion
This project successfully predicts customer churn using Logistic Regression. It helps identify customers who may leave a service and supports businesses in understanding customer behavior and improving customer retention strategies.

## Author
BCA Student
