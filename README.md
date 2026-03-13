# House Price Prediction using Machine Learning

## Overview
This project predicts the price of houses based on housing and socio-economic features using a machine learning regression model.

The goal is to demonstrate the complete ML workflow:
data preprocessing, feature selection, model training, evaluation, and prediction.

---

## Dataset
- Source: Boston Housing Dataset  
- Size: 506 records  
- Features: Crime rate, number of rooms, distance to employment centers, tax rate, etc.

---

## Problem Statement
To predict the median value of houses (`MEDV`) using housing-related attributes through a regression model.

---

## Approach
1. Data loading and inspection  
2. Data preprocessing  
3. Feature selection  
4. Train–test split  
5. Model training using Random Forest Regressor  
6. Model evaluation  
7. New house price prediction  

---

## Model Used
- Random Forest Regressor  

Chosen for:
- Capturing non-linear relationships  
- High accuracy on tabular datasets  
- Reduced overfitting  
- No requirement for feature scaling  

---

## Evaluation Metrics
- Root Mean Squared Error (RMSE)  
- R² Score  

---

## Tech Stack
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  

---

## How to Run
```bash
pip install -r requirements.txt

