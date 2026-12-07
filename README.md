# CS7830 Final Project: Evaluating the Impact of Feature Selection on Depression Classification Performance

## Project Overview

This project focuses on evaluating the impact of feature selection on depression classification using machine learning algorithms. The 2025 National Health Interview Survey (NHIS) dataset is used to classify individuals based on their depressive symptom severity.

The main objective of this project is to understand whether reducing the number of features improves classification performance and how different machine learning models perform on an imbalanced dataset.

## Dataset Information

- Dataset:2025 National Health Interview Survey (NHIS)
- Original dataset:24,215 records and 577 columns
- Records after cleaning the target variable:23,619
- Total features after preprocessing:965
- Target variable:PHQCAT_A

The target variable was converted into two classes:

- Class 0:None, minimal or mild depressive symptoms
- Class 1:Moderate or severe depressive symptoms

The dataset was divided into 70% training, 15% validation and 15% testing sets.

## Machine Learning Models

The following machine learning algorithms were implemented:

- Logistic Regression
- Random Forest
- XGBoost

Class weighting was also applied to address the class imbalance in the dataset.

Feature selection was performed to compare model performance using 25, 50, 100 and all 965 features across 15 experiments.

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Average Precision

## Directory Information

- **CS7830_Final_Project.ipynb:** Contains the complete implementation of data preprocessing, feature selection, model training, evaluation and visualization.
- **adult25.csv:** Original 2025 NHIS adult dataset.
- **adult-codebook.pdf:** Contains information about the dataset variables and response codes.
- **Requirements.txt:** Contains the Python libraries and versions used in this project.
- **figures/:** Contains the graphs generated during model evaluation and comparison.
- **results/:** Contains the experimental results, model performance metrics and feature importance in CSV format.

## How to Run the Project

1. Download or clone this repository.
2. Open CS7830_Final_Project.ipynb in Google Colab.
3. Install the required libraries listed in Requirements.txt.
4. Upload adult25.csv and adult-codebook.pdf to the Colab environment.
5. Run the notebook cells in order.

## Final Results

Weighted XGBoost with all 965 features achieved the highest validation F1-score and was selected as the final model.
The final model achieved the following results on the test dataset:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 0.9515 |
| Precision | 0.6390 |
| Recall | 0.7108 |
| F1-Score | 0.6730 |
| ROC-AUC | 0.9613 |
| Average Precision | 0.7383 |

The results showed that feature selection improved the F1-score of Logistic Regression and Random Forest, while Weighted XGBoost performed better when all features were included.

This project classifies survey-based depressive symptom severity and is not intended for clinical diagnosis.
