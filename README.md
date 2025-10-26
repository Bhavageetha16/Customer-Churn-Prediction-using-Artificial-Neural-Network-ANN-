Customer Churn Prediction using Artificial Neural Network (ANN)

Predicting customer churn is crucial for businesses to retain valuable customers and reduce revenue loss.
This project builds a deep-learning based Binary Classification model to identify customers most likely to churn.

📌 Project Overview

This project uses an Artificial Neural Network (ANN) to classify whether a customer will churn (exit) or stay based on demographics, account activity, and credit-related features.
The workflow includes data preprocessing, feature engineering, model training, evaluation, and performance visualization.

--Objectives

Predict churn behavior using machine learning

Build an effective deep learning classification pipeline

Improve business decision-making with retention insights

--Tech Stack

Python

TensorFlow / Keras

Scikit-Learn

Pandas

NumPy

Matplotlib / Seaborn

--Dataset

Contains customer attributes such as:

Credit Score

Age

Gender

Geography

Balance

Estimated Salary

Tenure

Number of products

Active status

Target Variable:

Exited → 1 (churned)

Stayed → 0

--Steps Performed
1.Data Preprocessing

2.Handle categorical data using:

3.Label Encoding

4.One-Hot Encoding

5.Balanced dataset using SMOTE (if used)

6.Feature Scaling using StandardScaler

7.Splitting into Train/Test sets

-- Model Development

Built ANN using Keras Sequential API

Multiple dense layers with ReLU activation

Output layer with Sigmoid activation

Optimizer: Adam

Loss: Binary Crossentropy

Epoch tuning

Evaluation

Confusion Matrix

Accuracy

Precision & Recall (optional)

Classification Report (optional)

--Model Performance

Achieved accuracy of ~85% – 90% (depends on tuning)

Good separation between churned vs. non-churned customers

Model generalizes well on unseen data

--Business Impact

✔ Helps companies identify at-risk customers
✔ Saves revenue through early retention strategies
✔ Enables targeted marketing campaigns
