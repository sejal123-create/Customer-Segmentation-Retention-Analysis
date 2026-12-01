# Customer Segmentation & Retention Analysis

## Project Overview
This project analyzes customer purchasing behavior using the Online Retail II dataset. It applies RFM analysis to segment customers and uses machine learning classification models to explore customer churn risk.

## Objectives
- Analyze customer purchasing patterns.
- Segment customers using RFM analysis.
- Identify high-value and at-risk customers.
- Build and compare machine learning classification models.
- Provide business recommendations to improve customer retention.

## Technologies
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost, Jupyter Notebook.

## Techniques
Data Cleaning, Exploratory Data Analysis, RFM Analysis, Customer Segmentation, Data Visualization, and Classification.

## Customer Segments
- Champions
- Loyal Customers
- Potential Loyalists
- At Risk
- Lost Customers

## Machine Learning Models
- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- XGBoost

## Dataset
Online Retail II dataset – available on Kaggle.

## Key Findings
- Identified 5 customer segments across 5,878 customers.
- Champions contributed approximately 72.13% of total revenue.
- Identified 967 at-risk customers.
- Compared five classification models for the Recency-based churn proxy.

## Important Note
The churn target is defined using customer inactivity (Recency greater than 180 days). Therefore, the model explores a Recency-based churn proxy rather than confirmed future churn.
