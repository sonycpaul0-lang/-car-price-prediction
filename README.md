# Automobile Price Prediction Using Machine Learning

## 1. Project Overview

This project focuses on developing a machine learning model to predict automobile prices using various vehicle characteristics.

A Chinese automobile company plans to enter the US market. The objective is to understand the factors influencing automobile prices in the American market and develop a predictive model that can help management make informed decisions about vehicle design, pricing and business strategy.

The project uses multiple regression algorithms to identify the best-performing model for predicting car prices.

## 2. Business Objectives

The primary objectives are:

- Identify the variables that significantly influence automobile prices.
- Understand how different vehicle characteristics relate to pricing.
- Build machine learning models to predict automobile prices.
- Compare the performance of different regression algorithms.
- Identify the best-performing model.
- Improve model performance through hyperparameter tuning.

## 3. Dataset Description

The project uses the Car Price Assignment dataset.

- **Observations:** 205
- **Original columns:** 26
- **Target variable:** `price`
- **Predictor variables:** Vehicle specifications and manufacturer information.

The dataset contains information about:

| Category | Examples |
|---|---|
| Engine specifications | enginesize, horsepower, cylindernumber |
| Vehicle dimensions | carlength, carwidth, carheight, wheelbase |
| Performance | citympg, highwaympg, peakrpm |
| Vehicle characteristics | fueltype, aspiration, carbody, drivewheel |
| Manufacturer | CarName |

The dataset is available from the [Google Drive dataset link](https://drive.google.com/file/d/1FHmYNLs9v0Enc-UExEMpitOFGsWvB2dP/view?usp=drive_link).

## 4. Technologies and Libraries

The project was developed using Python and Jupyter Notebook.

Libraries used:

- **Pandas:** Data manipulation and analysis.
- **NumPy:** Numerical computations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical visualization.
- **Scikit-learn:** Machine learning, preprocessing, evaluation and hyperparameter tuning.

## 5. Project Workflow

The project follows these stages:

1. **Data Loading:** Importing the dataset and examining its structure.
2. **Data Quality Assessment:** Checking missing values, duplicate records, data types and unique values.
3. **Exploratory Data Analysis:** Examining distributions, relationships, correlations and categorical variables.
4. **Data Preprocessing:** Removing irrelevant identifiers, extracting manufacturer information, cleaning company names and preparing categorical and numerical features.
5. **Model Development:** Building and training five regression algorithms.
6. **Model Evaluation:** Comparing models using R², Mean Squared Error and Mean Absolute Error.
7. **Feature Importance:** Identifying the variables that contribute most to predictive performance using permutation importance.
8. **Hyperparameter Tuning:** Applying GridSearchCV to optimize the Random Forest model.

## 6. Machine Learning Algorithms

Five regression algorithms were implemented:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor
5. Support Vector Regressor (SVR)

The dataset was divided into training and testing sets using an 80:20 split, with `random_state=42`.

Preprocessing pipelines were used to handle numerical
