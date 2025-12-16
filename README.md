# Loan Approval Prediction

## Overview

This project builds a **machine learning model to predict loan approval status** based on applicant information such as income, education, credit history, and loan amount. The workflow includes data exploration, preprocessing, feature engineering, model training, evaluation, and prediction on unseen test data.

The implementation is done in **Python** using **pandas, NumPy, matplotlib, and scikit-learn**.

---

## Dataset

* **Training data:** `loan-train.csv`
* **Test data:** `loan-test.csv`

### Target Variable

* `Loan_Status` (Approved / Not Approved)

### Key Features Used

* Gender
* Married
* Dependents
* Education
* Self_Employed
* LoanAmount
* Loan_Amount_Term
* Credit_History
* TotalIncome (engineered)
* Log-transformed income and loan amount features

---

## Steps Performed

### 1. Data Exploration

* Displayed dataset shape, structure, and summary statistics
* Visualized distributions using histograms and boxplots
* Analyzed relationships using cross-tabulation

### 2. Data Preprocessing

* Handled missing values:

  * Categorical features filled with **mode**
  * Numerical features filled with **mean**
* Applied **log transformation** to reduce skewness:

  * `LoanAmount_log`
  * `TotalIncome_log`

### 3. Feature Engineering

* Created a new feature:

  * `TotalIncome = ApplicantIncome + CoapplicantIncome`

### 4. Encoding & Scaling

* Encoded categorical variables using **LabelEncoder**
* Standardized features using **StandardScaler**

### 5. Train-Test Split

* Split training data into:

  * 80% training
  * 20% testing

---

## Models Used

### 1. Decision Tree Classifier

* Criterion: `entropy`
* Evaluated using accuracy score

### 2. Gaussian Naive Bayes

* Trained on the same feature set
* Compared performance using accuracy

---

## Model Evaluation

* Accuracy calculated using `sklearn.metrics.accuracy_score`
* Performance comparison between:

  * Decision Tree
  * Naive Bayes

---

## Test Data Prediction

* Applied the same preprocessing and feature transformations
* Used **Gaussian Naive Bayes** to predict loan approval status on `loan-test.csv`
* Output: predicted loan approval labels

---

## Requirements

```
pandas
numpy
matplotlib
scikit-learn
```

---

## How to Run

1. Place `loan-train.csv` and `loan-test.csv` in the project directory
2. Run the Python script or Jupyter Notebook sequentially
3. View model accuracy and prediction outputs

---

## Future Improvements

* Use One-Hot Encoding instead of Label Encoding
* Apply cross-validation
* Try ensemble models (Random Forest, XGBoost)
* Evaluate using precision, recall, and ROC-AUC

---

## Author

Loan Approval Prediction Project
