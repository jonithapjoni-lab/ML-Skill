# Week 1 – Linear Regression Using Superstore Dataset

## Overview
This project predicts product sales using Linear Regression.

## Dataset
- **Dataset:** Sample - Superstore.csv
- **Input:** Quantity, Discount
- **Target:** Sales

## Technologies
Python, Pandas, NumPy, Matplotlib, Scikit-learn and Jupyter Notebook.

## Workflow
1. Load and explore the dataset.
2. Clean missing values and convert data types.
3. Select input and target variables.
4. Split data into 80% training and 20% testing.
5. Train the Linear Regression model.
6. Predict sales and evaluate using MAE and R² Score.

## Conclusion
Successfully implemented Linear Regression to predict sales using the Superstore dataset.

# Week 2- Customer Churn Prediction Using Logistic Regression

## Overview
This project predicts whether a customer will leave or continue using a service using Machine Learning.

## Dataset
Telco Customer Churn Dataset containing 7,043 records and 21 columns.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

## Process
1. Load the customer churn dataset.
2. Select input features and target variable.
3. Handle missing values.
4. Convert categorical data into numerical values.
5. Split data into 80% training and 20% testing.
6. Train the Logistic Regression model.
7. Predict customer churn.
8. Calculate model accuracy.

## Result
The model achieved approximately **80.41% accuracy**.

## Conclusion
Successfully developed a Logistic Regression model to predict customer churn and identify customers who may leave the service.

# Week-3 Customer Segmentation Using K-Means Clustering

## Overview
This project uses the K-Means Clustering algorithm to group customers based on their Annual Income and Spending Score.

## Dataset
Mall_Customers.csv

## Technologies Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Process
1. Load the dataset.
2. Select required features.
3. Apply feature scaling.
4. Perform K-Means clustering.
5. Visualize customer groups.
6. Evaluate using Silhouette Score.

## Conclusion
Customers are grouped into 5 clusters based on their income and spending behaviour. This helps businesses understand customer behaviour and improve marketing strategies.

# Week 4 – Electric Vehicle Price Prediction Using Ridge Regression

## Project Overview
This project focuses on predicting Indian Electric Vehicle prices using Ridge Regression. It analyzes vehicle features such as Range, Power and Battery to predict prices and studies the impact of different alpha values on model performance.

## Dataset
- **Dataset Name:** Indian Electric Vehicle Dataset
- **Input Features:** Range, Power, Battery
- **Target Variable:** Price

## Data Preprocessing
- Checked and handled missing values.
- Encoded categorical variables using Label Encoding.
- Split the dataset into 80% training and 20% testing data.
- Standardized input features using StandardScaler.

## Model Used
- Ridge Regression
- Regularization parameter (Alpha): 1.0
- Tested different alpha values to analyze model complexity and accuracy.

## Evaluation Metrics
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

## Visualization
- EV Price Distribution
- Price vs Vehicle Range
- Alpha vs R² Score

## Conclusion
The Ridge Regression model predicts electric vehicle prices using vehicle specifications. Different alpha values are analyzed to understand regularization, prediction accuracy and overfitting.
