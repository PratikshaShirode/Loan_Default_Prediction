# Loan Default Prediction using Machine Learning

# Problem Statement

Financial institutions face significant losses due to loan defaults. The goal of this project is to build a machine learning model that can predict whether a customer is likely to default on a loan, enabling better risk management and decision-making.

---

# Objective

* Predict the probability of loan default
* Identify high-risk customers
* Support data-driven credit approval decisions

---

# Dataset

* Structured financial dataset containing customer demographics, loan details, and repayment history
* Includes both **modeling data** and **out-of-time (OOT) validation data**
* Contains **numerical and categorical features with missing values**

---

# Approach / Methodology

# 1. Data Preprocessing

* Handled missing values using **median imputation**
* Created **missing indicator flags** for important variables
* Cleaned and standardized categorical features

# 2. Exploratory Data Analysis (EDA)

* Analyzed distribution of variables
* Identified key features influencing loan default
* Detected class imbalance in dataset

# 3. Feature Engineering

* Applied **target encoding** for categorical variables
* Removed redundant and less important features

# 4. Model Building

* Used **XGBoost Classifier** for prediction
* Applied **stratified train-validation split (80-20)**
* Used **early stopping** to prevent overfitting

# 5. Model Evaluation

* Evaluated using **ROC-AUC score (~0.85+)**
* Ensured model stability using **OOT validation**

---

# Technologies Used

* Python
* Pandas, NumPy
* Scikit-learn
* XGBoost
* Matplotlib, Seaborn

---

# Results

* Achieved **~0.85+ ROC-AUC**, indicating strong predictive performance
* Successfully identified high-risk customers
* Improved model generalization using OOT validation

---

# Business Impact

* Helps financial institutions reduce **loan default risk**
* Enables **better credit scoring and decision-making**
* Supports **data-driven lending strategies**

---

# Future Improvements

* Hyperparameter tuning for further performance improvement
* Use of advanced models like LightGBM
* Deployment as a web application using Flask/Django

---

#  Conclusion

This project demonstrates an end-to-end machine learning pipeline for solving a real-world financial problem using advanced techniques like XGBoost and target encoding.
