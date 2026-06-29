# Linear Regression with Scikit-learn

## Overview

This project presents an implementation of a complete machine learning workflow for predicting house prices using linear regression. The model is trained with Scikit-learn's `SGDRegressor`, which optimizes model parameters through Gradient Descent, and is compared with the analytical solution provided by `LinearRegression`.

The project focuses on applying fundamental machine learning practices, including data preprocessing, feature scaling, model selection, performance evaluation, and polynomial feature engineering.

---

## Features

* Load and preprocess housing data
* Split the dataset into training, cross-validation, and test sets
* Normalize input features using `StandardScaler`
* Train a linear regression model with `SGDRegressor`
* Evaluate performance using Mean Squared Error (MSE)
* Generate polynomial features (degrees 1–10)
* Select the optimal polynomial degree using cross-validation
* Compare the Gradient Descent model with Scikit-learn's `LinearRegression`
* Compare model performance with a baseline predictor
* Visualize model predictions

---

## Machine Learning Pipeline

1. Load the dataset.
2. Split the data into training, cross-validation, and test sets.
3. Normalize the input features.
4. Train a linear regression model using Gradient Descent.
5. Evaluate model performance on the training and cross-validation sets.
6. Generate polynomial features for multiple degrees.
7. Select the model with the lowest cross-validation error.
8. Evaluate the selected model on the test set.
9. Compare the results with a baseline model and Scikit-learn's `LinearRegression`.

---

## Evaluation

Model performance is evaluated using Mean Squared Error (MSE) on:

* Training Set
* Cross-Validation Set
* Test Set

The final model is selected exclusively using cross-validation before being evaluated on unseen test data.

---

## Technologies

* Python
* NumPy
* Matplotlib
* Scikit-learn

  * SGDRegressor
  * LinearRegression
  * StandardScaler
  * PolynomialFeatures
  * train_test_split
  * mean_squared_error

---

## Project Structure

```text
Linear_Regression_With_Sklearn/
│
├── Sklearn_Linear_Regression_Implementation.ipynb
├── houses.txt
└── README.md
```

---

## Learning Outcomes

This project provided practical experience with:

* Data preprocessing
* Feature normalization
* Gradient Descent optimization
* Polynomial regression
* Model selection using cross-validation
* Regression model evaluation
* Baseline model comparison
* End-to-end machine learning workflow

---

## Conclusion

This project demonstrates the implementation of a complete supervised machine learning pipeline using Scikit-learn. It emphasizes proper model evaluation, polynomial feature engineering, Gradient Descent optimization, and comparison with the analytical Linear Regression solution.
