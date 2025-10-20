# AI-ML-Assignment-2-Linear-Regression

Predicting House Prices with Linear Regression

Author: Mateusz Ozog

Project Overview

This project uses a Linear Regression model to predict house prices from the Ames Housing dataset.
The goal is to predict the SalePrice of a home using features such as square footage, overall quality, and age of the house.

Dataset

File: train.csv

Target Variable: SalePrice (the price of the house)

Features Used:

GrLivArea – above ground living area (sqft)

OverallQual – overall material and finish quality

house_age – new feature created as 2025 - YearBuilt

Steps

Data Cleaning:

Converted “NA” strings into missing values (NaN)

Dropped rows with missing data for a clean dataset

Feature Engineering:

Created a new column house_age

Selected important numeric features for training

Model Training:

Split the data into 80% training and 20% testing

Trained a Linear Regression model

Evaluation:

Calculated Mean Squared Error (MSE) and R² score

Created a scatter plot comparing actual vs. predicted prices

Results
Metric	Value
MSE	   1,865,108,216.81 
R²	   0.7568 