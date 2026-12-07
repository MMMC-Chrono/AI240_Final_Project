# Predicting Electric Vehicle Driving Range from Vehicle Specifications

**Author:** Cin

## Description
This project uses supervised machine learning to predict the driving range (in kilometers) of electric vehicles based on technical specifications such as battery capacity, energy efficiency, motor torque, top speed, acceleration, vehicle dimensions, and drivetrain type. By exploring the dataset, preprocessing missing and categorical features, and comparing multiple regression algorithms, the model accurately estimates how far an EV can travel on a single charge.

## Dataset
* **Dataset Name:** Electric Vehicle Specifications Dataset (2025) (`electric_vehicles_spec_2025.csv`)
* **Dataset Link:** https://www.kaggle.com/datasets/urvishahir/electric-vehicle-specifications-dataset-2025

## Machine Learning Algorithms Used
* **Linear Regression**
* **Decision Tree Regressor**
* **Random Forest Regressor** (Best performing model: $R^2 = 0.9662$, MAE = $13.54\text{ km}$)

## Machine Learning Libraries Used
* **Pandas** (data loading, cleaning, and manipulation)
* **NumPy** (numerical operations)
* **Scikit-Learn** (`train_test_split`, `StandardScaler`, `LinearRegression`, `DecisionTreeRegressor`, `RandomForestRegressor`, and evaluation metrics)
* **Matplotlib & Seaborn** (data exploration and model evaluation visualizations)
