# 📱 Mobile Price Prediction using Machine Learning

## Project Overview

The Mobile Price Prediction System is a Machine Learning project that predicts the price range of a mobile phone based on its technical specifications.

The goal of this project is to build a predictive model that can help companies and consumers estimate mobile phone prices based on features such as RAM, battery power, screen size, and processor performance.

This project demonstrates data preprocessing, exploratory data analysis (EDA), feature engineering, model training, and evaluation using machine learning algorithms.

## Problem Statement

Mobile phone prices depend on multiple technical features.
Manually estimating the price category of a phone based on specifications can be difficult.

This project aims to build a machine learning model that accurately predicts the price range of a mobile phone using its specifications.

## Dataset Information

The dataset contains mobile phone specifications and their corresponding price ranges.

Features include:

Battery Power

RAM

Internal Memory

Screen Height

Screen Width

Pixel Resolution

Number of Cores

Mobile Depth

Weight

Camera Specifications

Touch Screen Support

4G Support

WiFi Availability

Target Variable

price_range

#### Price categories:

0 → Low Cost

1 → Medium Cost

2 → High Cost

3 → Very High Cost

## Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Jupyter Notebook

## Machine Learning Workflow

The project follows a complete ML pipeline:

1️⃣ Data Collection

Loaded training and testing datasets using Pandas

2️⃣ Data Exploration (EDA)

Checked dataset shape and structure

Examined feature distributions

Identified relationships between variables

3️⃣ Data Preprocessing

Handled missing values

Feature selection

Data transformation

4️⃣ Model Building

Different machine learning algorithms were applied to predict price categories.

Examples include:

Logistic Regression

Random Forest

Decision Tree

K-Nearest Neighbors

5️⃣ Model Evaluation

Models were evaluated using:

Accuracy Score

Confusion Matrix

Classification Metrics

## Results

The machine learning model successfully predicts the price category of mobile phones based on their specifications.

## Key insights:

RAM is one of the most important factors affecting mobile price

Battery power and processor cores also significantly influence price

Higher resolution and larger screens generally correlate with higher price categories.

## Example Use Case

This model can be used by:

Mobile manufacturers for pricing strategy

E-commerce platforms for price estimation

Consumers to compare device value

## Future Improvements

Deploy the model using Streamlit Web App

Implement Deep Learning models

Improve model accuracy using hyperparameter tuning

Build interactive dashboards
