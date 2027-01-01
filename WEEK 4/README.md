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
