# California Housing Price Prediction

This project implements machine learning regression models to predict median house prices in California districts using the California Housing dataset.

## Project Overview

The project demonstrates a complete machine learning workflow including:

- Data loading and preprocessing
- Exploratory Data Analysis (EDA)
- Train–test splitting
- Pipeline-based Linear Regression modeling
- Outlier detection using residual analysis
- Model retraining after outlier removal
- Model evaluation using RMSE, MAE, and R²

## Dataset

The dataset used is the California Housing dataset provided by scikit-learn.  
It contains socio-economic and geographic features such as:

- Median income
- House age
- Average rooms
- Population
- Latitude and longitude

## Models Implemented

1. Linear Regression Pipeline (Baseline)
2. Linear Regression Pipeline (After Outlier Removal)
3. Random Forest Baseline Model

## Evaluation Metrics

The models are evaluated using:

- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² Score

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

california-housing-regression/
│
├── data/
│   └── california_housing.csv
│
├── models/
│   ├── linear_regression_pipeline.pkl
│   ├── linear_regression_pipeline_no_outliers.pkl
│   └── random_forest_baseline_bundle.pkl
│
├── california_housing_regression.ipynb
├── README.md
└── .gitignore

## Future Improvements

- Hyperparameter tuning
- Cross-validation
- Advanced models such as Gradient Boosting
- Model deployment using an API