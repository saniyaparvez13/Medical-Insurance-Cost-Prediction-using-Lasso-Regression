# Project Overview

This project focuses on predicting medical insurance charges using Machine Learning. The objective is to estimate an individual's insurance cost based on demographic and health-related factors such as age, BMI, gender, smoking status, and number of children.
To improve prediction performance, feature engineering techniques were applied and a Lasso Regression model with Cross-Validation (LassoCV) was used to automatically select the optimal regularization parameter.

# Problem Statement

Insurance companies need accurate estimates of medical expenses to determine premiums and assess risk. Manual analysis can be time-consuming and may not capture complex relationships between customer attributes and insurance costs.
This project builds a predictive model that can estimate medical insurance charges based on customer information.

# Dataset Information
The dataset contains information about insurance beneficiaries and their corresponding medical charges.

# Features
Feature	     Description
age	         Age of the individual
sex	         Gender of the individual
bmi	         Body Mass Index
children	   Number of dependents covered by insurance
smoker	     Smoking status
region	     Residential region

# Target Variable 
Variable	 Description
charges	   Medical insurance cost

# Data Preprocessing

The following preprocessing steps were performed:
Removed unnecessary columns.
Converted categorical variables into numerical format.
Encoded gender and smoking status.
Handled missing values.
Created additional interaction features to capture relationships between variables. 

# Feature Engineering

To improve model performance, new features were created:
Age × Smoker
BMI × Smoker
These interaction features help the model better understand how smoking influences insurance costs across different age groups and BMI levels.

# Data Visualization
Exploratory data analysis was performed using scatter plots to visualize the relationship between:
BMI and Insurance Charges
Smoking Status and Insurance Charges
This analysis helps identify important patterns and trends within the dataset.

# Model Used
# Lasso Regression (LassoCV)

Lasso Regression is a regularized linear regression technique that:

Reduces overfitting
Performs feature selection
Improves model generalization
Automatically identifies the most suitable regularization parameter through cross-validation
Cross-validation was used to determine the optimal alpha value for the model.

# Train-Test Split

The dataset was divided into:

67% Training Data
33% Testing Data
This allows the model to learn from historical data and evaluate its performance on unseen observations.

# Evaluation Metrics

The model was evaluated using:
Mean Squared Error (MSE)
Measures the average squared difference between actual and predicted insurance charges.
Lower values indicate better performance.
R² Score
Measures how well the model explains the variance in insurance charges.
Values closer to 1 indicate better predictive performance.
children	Number of dependents covered by insurance
smoker	Smoking status
region	Residential region
