# Multiple Linear Regression - Superstore Sales Prediction

## Project Overview

This project uses **Multiple Linear Regression** to predict sales using the Sample Superstore dataset.

The model uses three independent variables: Quantity, Discount, and Profit to predict the target variable Sales.

## Dataset

- Dataset Name: Sample Superstore
- Total Records: 9,994
- Total Columns: 21
- Target Variable: Sales

## Objectives

- Understand and analyze the Superstore dataset.
- Perform data exploration using Pandas.
- Build a Multiple Linear Regression model.
- Predict Sales using Quantity, Discount, and Profit.
- Evaluate model performance using regression metrics.
- Visualize actual and predicted sales.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Input and Output Variables

**Independent Variables (X):**
- Quantity
- Discount
- Profit

**Dependent Variable (Y):**
- Sales

## Project Workflow

1. Import the required Python libraries.
2. Load the Sample Superstore dataset.
3. Explore the dataset using `head()`, `info()`, and `describe()`.
4. Check the dataset shape, data types, and missing values.
5. Select independent and dependent variables.
6. Split the dataset into training and testing sets.
7. Build and train the Multiple Linear Regression model.
8. Predict sales using the trained model.
9. Evaluate the model performance.
10. Visualize the prediction results.

## Model Evaluation

The model performance is evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R² Score

## Visualizations

- Actual vs Predicted Sales Plot
- Residual Plot

## Conclusion

This project demonstrates how Multiple Linear Regression can be implemented using Python and Scikit-learn to predict sales based on multiple numerical features from the Sample Superstore dataset.
