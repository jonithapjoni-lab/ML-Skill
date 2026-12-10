# Week 1 – Linear Regression Using Superstore Dataset

## Project Overview
This project focuses on implementing a Machine Learning model using Linear Regression on the Sample Superstore dataset. The main objective is to predict product sales based on Quantity and Discount using Python.

## Dataset
- **Dataset Name:** Sample - Superstore.csv
- **Input Features:** Quantity, Discount
- **Target Variable:** Sales

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Imported the required Python libraries.
2. Loaded the Sample Superstore dataset.
3. Explored the dataset using head(), tail(), describe(), shape(), and info().
4. Checked and converted the required columns into numeric data types.
5. Handled missing values by removing incomplete records.
6. Selected Quantity and Discount as input features.
7. Selected Sales as the target variable.
8. Split the dataset into 80% training data and 20% testing data.
9. Built and trained a Linear Regression model.
10. Predicted sales values using the trained model.
11. Evaluated the model using Mean Absolute Error (MAE) and R² Score.

## Model Evaluation
The model performance is evaluated using:
- **Mean Absolute Error (MAE):** Measures the average prediction error.
- **R² Score:** Measures how well the model explains the variation in sales.

## Conclusion
This project demonstrates the implementation of Linear Regression using the Sample Superstore dataset. It helps understand data preprocessing, feature selection, model training, sales prediction, and model evaluation using Python and Scikit-learn.
