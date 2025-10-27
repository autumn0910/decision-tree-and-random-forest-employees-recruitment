# Employee Recruitment Prediction using Decision Tree and Random Forest

This project applies Decision Tree and Random Forest classification models to predict employee job changes using the `data-employee-recruitment.csv` dataset. It was developed as part of a machine learning assignment focused on model training, tuning, and interpretation.

## Overview

The dataset includes features such as gender, education level, company size, and other employment-related attributes. The objective is to build models that can predict whether a candidate is likely to change jobs and to analyze the factors that influence this decision.

## Objectives

1. Load and clean the dataset; perform exploratory data analysis and visualization.
2. Check for class imbalance and apply **SMOTE** or other resampling techniques if necessary (only on the training set).
3. Use **GridSearchCV** to tune hyperparameters for both Decision Tree and Random Forest models.
4. Train a **Random Forest** model and analyze **feature importance**.
5. Train a **Decision Tree** classifier and visualize its tree structure, interpreting decision rules and observed patterns.

## Discussion Topics

* Identification of key features that most strongly affect job change predictions.
* Comparison of performance between Decision Tree and Random Forest models.
* Interpretation of Decision Tree splits and the intuitiveness of its rules.
* Application of predictive models in real-world hiring and retention strategies.
* Reflection on challenges, insights, and potential improvements.

## Tools and Libraries

* Python
* pandas, numpy
* scikit-learn
* imbalanced-learn
* matplotlib, seaborn

## File Structure

```
├── data-employee-recruitment.csv
├── 240141-assignment3-notebook.ipynb
├── README.md
└── requirements.txt
```

## Results

* The dataset showed moderate imbalance and was corrected using SMOTE applied only to the training set.
* The **Random Forest** model outperformed the **Decision Tree** in most evaluation metrics due to its ensemble nature and better generalization.
* Feature importance analysis highlighted attributes such as education level, previous company size, and relevant experience as key predictors.
* Visualization of the Decision Tree provided interpretable insights into how the model makes classification decisions.

## How to Run

1. Install dependencies listed in `requirements.txt`.
2. Place the dataset file in the same directory as the notebook.
3. Open and run `240141-assignment3-notebook.ipynb` step by step.

## Example requirements.txt

```
python>=3.8
pandas
numpy
scikit-learn
imbalanced-learn
matplotlib
seaborn
```

---

*Developed as part of a Machine Learning course assignment on Decision Tree and Random Forest classification.*

