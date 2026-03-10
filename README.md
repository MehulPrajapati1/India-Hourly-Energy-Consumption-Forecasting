# India Hourly Electricity Consumption Forecasting System

## Overview
This project is a machine learning-based forecasting system designed to predict hourly electricity demand across India using historical grid load data. The system applies time-series feature engineering and regression modelling techniques to analyze demand patterns and generate accurate short-term electricity consumption forecasts. The goal of the project is to provide insights that can support electricity demand planning and grid management.

## Key Features
- Hourly electricity demand forecasting for India's national grid
- Time-series feature engineering using temporal and lag variables
- Machine learning model implemented using Ridge Regression with cross-validation
- Interactive demand forecasting dashboard built with Streamlit
- Grid status classification to identify high-demand periods

## Technology Stack
- Python
- Pandas & NumPy (data processing)
- scikit-learn (machine learning)
- Matplotlib (data visualization)
- Streamlit (interactive dashboard)

## Dataset
The model is trained on a multi-year dataset containing hourly electricity demand records for India. The dataset includes time-based information used to generate features such as hour, day, month, day of week, and lag variables.

## Model Performance
The Ridge Regression model achieved strong predictive performance with an R² score greater than 0.90 on the test dataset, demonstrating its ability to capture electricity demand patterns.

## Applications
- Electricity demand forecasting
- Grid load analysis
- Energy planning and decision support
- Data-driven insights for power system operations

## Learning Outcomes
This project demonstrates practical experience in:
- Time-series data analysis
- Feature engineering
- Machine learning model development
- Building interactive analytical dashboards
