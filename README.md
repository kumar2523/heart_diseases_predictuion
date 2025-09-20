Heart Disease Prediction using Logistic Regression

This project demonstrates a machine learning workflow to predict heart disease using the Cleveland Heart Disease dataset from the UCI Machine Learning Repository. The model employs Logistic Regression and multiple validation techniques to evaluate performance.

Project Overview

The main steps in this project are:

Data Loading & Preprocessing

The dataset is imported from the UCI repository.

Column names are added for clarity.

Missing values (denoted by ?) are handled using mean imputation.

Feature Scaling

All features are scaled using StandardScaler to ensure uniformity for the logistic regression model.

Model Selection

Logistic Regression is used to classify patients based on heart disease risk.

max_iter is set to 1000 to ensure convergence.

Validation Techniques

Validation Set Approach: The dataset is split into training and validation sets. Performance metrics (Accuracy, Precision, Recall, F1-score) are calculated on the validation set.

K-Fold Cross-Validation: Model performance is evaluated using 5-fold cross-validation.

Stratified K-Fold Cross-Validation: Ensures balanced class distribution across folds.

Leave-One-Out Cross-Validation (LOO): Each sample is used once as a test set.

Performance Metrics

Accuracy, Precision, Recall, and F1-score are reported.

A confusion matrix is visualized for the validation set predictions.

Dependencies

Python 3.x

Libraries: numpy, pandas, matplotlib, seaborn, scikit-learn

How to Use

Clone the repository.

Install dependencies using pip install -r requirements.txt.

Run the notebook or script to train the model and view evaluation results.

Outcome

The project provides a comprehensive evaluation of Logistic Regression performance on the heart disease dataset using multiple validation strategies. The model’s predictions are visualized with a confusion matrix, and key performance metrics are reported to assess classification effectiveness.
