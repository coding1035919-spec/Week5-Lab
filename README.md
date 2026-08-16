# Week5-Lab

# Week 5 Lab – Tree-Based Models with Scikit-Learn

## Overview

This lab focused on tree-based machine learning models using Scikit-Learn. Several regression algorithms were trained and evaluated using the California Housing dataset, allowing comparison between a single decision tree and ensemble tree methods.

## Tasks Completed

### Dataset Preparation

- Loaded the California Housing dataset
- Explored dataset features and target variables
- Split the data into training and testing datasets

### Decision Tree Regressor

- Created a Decision Tree Regressor model
- Trained the model using training data
- Generated predictions on test data
- Measured performance using Mean Squared Error (MSE)
- Visualised the decision tree structure

### Random Forest Regressor

- Created a Random Forest Regressor model
- Trained the ensemble model
- Generated predictions
- Evaluated performance using Mean Squared Error (MSE)

### Gradient Boosting Regressor

- Created a Gradient Boosting Regressor model
- Trained the model
- Generated predictions
- Evaluated performance using Mean Squared Error (MSE)

## Model Comparison

| Model | MSE |
|---------|---------|
| Decision Tree Regressor | 0.4952 |
| Random Forest Regressor | 0.2554 |
| Gradient Boosting Regressor | 0.2940 |

The Random Forest Regressor achieved the lowest Mean Squared Error, indicating the best predictive performance among the three models tested. 【1-30fbd4】

## Reflection

In this lab, I learned how tree-based algorithms can be used for regression problems. I trained and evaluated Decision Tree, Random Forest, and Gradient Boosting models using the California Housing dataset. By comparing Mean Squared Error values, I observed that ensemble methods provided more accurate predictions than a single decision tree. This demonstrated how combining multiple trees can improve model performance and reduce prediction error. The lab provided practical experience in training, evaluating, and comparing machine learning models using Scikit-Learn.

## Technologies Used

- Python
- Scikit-Learn
- Pandas
- NumPy
- Google Colab

## Files

- Week5_Tree_Based_Models.ipynb
- Week5_Tree_Based_Models.pdf
- README.md

## Key Learning Outcomes

- Understanding Decision Trees
- Understanding Random Forests
- Understanding Gradient Boosting
- Training regression models
- Generating predictions
- Using Mean Squared Error (MSE)
- Comparing machine learning models
- Understanding ensemble learning methods
