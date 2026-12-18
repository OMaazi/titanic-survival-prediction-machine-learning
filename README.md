
# Titanic Survival Prediction Using Machine Learning

## Project Overview

This project uses Machine Learning to predict whether passengers aboard the Titanic survived or not, based on passenger information.

Using the Titanic dataset, the project explores passenger characteristics, preprocesses data, and builds a Random Forest Classification model to predict survival outcomes.

## Project Objectives

- Explore and understand the Titanic dataset.
- Perform Exploratory Data Analysis (EDA).
- Identify patterns in passenger survival.
- Handle missing numerical and categorical values.
- Encode categorical features.
- Train a Random Forest Classification model.
- Evaluate model performance.
- Generate predictions for Kaggle submission.

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook / Google Colab

## Machine Learning Algorithm

### Random Forest Classifier

A supervised Machine Learning algorithm that combines multiple decision trees to predict passenger survival.

The model uses 300 decision trees and class weighting to help address class imbalance.

## Dataset Features

The model uses the following passenger features:

- Pclass – Passenger class
- Sex – Passenger gender
- Age – Passenger age
- SibSp – Number of siblings/spouses aboard
- Parch – Number of parents/children aboard
- Fare – Ticket fare
- Embarked – Port of embarkation

## Data Preprocessing

- Numerical missing values are handled using median imputation.
- Categorical missing values are handled using most-frequent imputation.
- Categorical variables are encoded using One-Hot Encoding.
- Data is divided into training and validation sets.

## Model Evaluation

The model is evaluated using:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Project Structure

- `titanic_survival_training.ipynb` – Complete Jupyter Notebook containing data exploration, preprocessing, model training, evaluation, and prediction.
- `train.csv` – Training dataset.
- `test.csv` – Test dataset.
- `gender_submission.csv` – Sample Kaggle submission file.
- `titanic_submission.csv` – Generated survival predictions.

## How to Run

1. Clone this repository.
2. Install the required libraries:

   pip install pandas numpy matplotlib scikit-learn

3. Place the Titanic CSV datasets in the project directory.
4. Open the notebook using Jupyter Notebook or Google Colab.
5. Run the notebook cells sequentially.
6. The model generates `titanic_submission.csv`.

## Skills Demonstrated

- Python Programming
- Machine Learning
- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis
- Feature Engineering
- Random Forest Classification
- Model Evaluation
- Predictive Analytics

## Author

Ukachukwu Emmanuel
