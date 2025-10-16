# Logistic Regression on the Titanic Dataset

This Jupyter Notebook demonstrates the application of Logistic Regression to predict survival on the Titanic using the famous Titanic dataset. The project includes exploratory data analysis (EDA), data preprocessing, model training, and evaluation.

## Table of Contents
- [Introduction](#introduction)
- [Dataset](#dataset)
- [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
- [Data Preprocessing](#data-preprocessing)
- [Model Training](#model-training)
- [Evaluation](#evaluation)
- [Results](#results)
- [Requirements](#requirements)
- [Usage](#usage)

## Introduction
The goal of this project is to build a logistic regression model to predict whether a passenger survived the Titanic disaster based on features such as age, gender, passenger class, and more.

## Dataset
The dataset used is `titanic_train.csv`, which contains the following columns:
- `PassengerId`
- `Survived`
- `Pclass`
- `Name`
- `Sex`
- `Age`
- `SibSp`
- `Parch`
- `Ticket`
- `Fare`
- `Cabin`
- `Embarked`

## Exploratory Data Analysis (EDA)
The EDA includes:
- Checking for missing values using heatmaps
- Visualizing survival counts by gender and passenger class
- Distribution of passenger ages

### Key Visualizations
- **Missing Data Heatmap**: Identifies columns with missing values (particularly `Age` and `Cabin`)
- **Survival by Gender**: Shows females had higher survival rates
- **Survival by Passenger Class**: Demonstrates higher survival rates in first class
- **Age Distribution**: Histogram showing the age distribution of passengers

## Data Preprocessing
- Handling missing values (e.g., in the `Age` and `Cabin` columns)
- Encoding categorical variables (e.g., `Sex`, `Embarked`)
- Feature selection and engineering

## Model Training
A logistic regression model is trained using:
- **Features**: `Pclass`, `Sex`, `Age`, `SibSp`, `Parch`, `Fare`, `Embarked`
- **Target**: `Survived`

## Evaluation
The model is evaluated using:
- Accuracy score
- Confusion matrix
- Classification report

## Results
The logistic regression model achieves an accuracy of approximately 80% on the test set, demonstrating its effectiveness in predicting survival on the Titanic.

## Requirements
To run this notebook, you need the following Python libraries:
- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `scikit-learn`

Install the required packages using:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn