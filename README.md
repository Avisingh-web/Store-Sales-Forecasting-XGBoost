# Store Sales Forecasting using XGBoost

## Project Overview

This project predicts retail store sales using machine learning techniques on historical sales data from the Kaggle Store Sales dataset.

The objective is to forecast sales by analyzing store information, product categories, promotions, and temporal patterns.

## Dataset

Source: Kaggle Store Sales Time Series Forecasting

Data Used:

* train.csv
* stores.csv
* transactions.csv
* oil.csv
* holidays_events.csv

Total Records: 3,000,888+

## Features Used

* store_nbr
* family_encoded
* year
* month
* day
* dayofweek
* onpromotion

Target Variable:

* sales

## Models Compared

### Linear Regression

* R² Score: 0.195

### XGBoost Regressor

* R² Score: 0.893
* MAE: 113.75
* RMSE: 354.22

## Results

XGBoost significantly outperformed Linear Regression and achieved strong forecasting performance.

Top Influencing Features:

* Store Number
* Product Family
* Promotions
* Day of Week
* Month

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-Learn
* XGBoost
* Google Colab

## Author

Avi Singh
