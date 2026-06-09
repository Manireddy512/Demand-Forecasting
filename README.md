# Demand Forecasting System

## Overview

This project predicts product demand using Machine Learning techniques and provides an interactive web interface built with Streamlit.

The model analyzes factors such as product price, discount percentage, inventory levels, promotions, competitor pricing, and product category to forecast future demand accurately.

## Features

* Demand prediction using XGBoost Regressor
* Interactive Streamlit web application
* Data preprocessing and feature engineering
* Label encoding for categorical variables
* Hyperparameter tuning using RandomizedSearchCV
* Model persistence using Pickle
* Real-time demand forecasting

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* XGBoost
* Streamlit
* Matplotlib
* Seaborn

## Machine Learning Workflow

1. Data Collection
2. Data Cleaning
3. Feature Engineering
4. Label Encoding
5. Train-Test Split
6. Hyperparameter Tuning
7. XGBoost Model Training
8. Model Evaluation
9. Model Serialization
10. Streamlit Deployment

## Input Features

| Feature            | Description              |
| ------------------ | ------------------------ |
| Price              | Product price            |
| Discount           | Discount percentage      |
| Inventory Level    | Available inventory      |
| Promotion          | Promotion status (0/1)   |
| Competitor Pricing | Competitor product price |
| Category           | Product category         |

## Model Used

**XGBoost Regressor**

The model was optimized using RandomizedSearchCV to improve prediction accuracy and generalization performance.

## Performance Metrics

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* R² Score

## Streamlit Application

The web application allows users to:

* Enter product details
* Select category information
* Predict expected demand instantly
* View demand forecasts in real time

## Future Improvements

* Time-series forecasting integration
* Sales trend visualization dashboard
* Cloud deployment
* Automated retraining pipeline
* Multiple forecasting model comparison

## Project Outcome

The system helps businesses estimate future product demand, optimize inventory management, reduce stock shortages, and improve supply chain planning.
