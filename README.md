# DA5401 A8: Ensemble Learning for Complex Regression Modeling on Bike Share Data

## Name: Harshit Shukla
## Roll no: DA25S003

## 1. Methodology

This project focuses on **predicting bike rental counts** using various **regression and ensemble learning techniques** to explore the trade-offs between bias and variance.
The analysis is structured into four key parts:

### **PART A: Data Preprocessing and Baseline Modeling**

* Loaded the `hour.csv` dataset and set **`cnt`** (total bike rentals) as the target variable.
* Removed irrelevant columns: `instant`, `dteday`, `casual`, `registered`.
* Applied **One-Hot Encoding** to categorical features (`season`, `weathersit`, `mnth`, `hr`) to prepare data for regression models.
* Split the dataset into **training** and **testing** sets.
* Trained two baseline models:

  * **Linear Regression**
  * **Decision Tree Regressor (max_depth=6)**
* Chose the model with the lower **RMSE** as the baseline reference.

### **PART B: Ensemble Techniques for Bias and Variance Reduction**

#### **Bagging Regressor (Variance Reduction)**

* Implemented a **Bagging Regressor** using the Decision Tree from the baseline as the base estimator.
* Trained with multiple estimators (e.g., 50–1500).
* Objective: reduce model **variance** and improve stability through bootstrapping.

#### **Gradient Boosting Regressor (Bias Reduction)**

* Implemented **Gradient Boosting Regressor** to sequentially correct prediction errors of weak learners.
* Objective: reduce **bias** and improve overall prediction accuracy.

### **PART C: Stacking for Optimal Performance**

* Combined multiple diverse models through **Stacking** to achieve an optimal balance between bias and variance.
* **Base (Level-0) Learners:**

  * K-Nearest Neighbors Regressor
  * Bagging Regressor
  * Gradient Boosting Regressor
* **Meta (Level-1) Learner:** Ridge Regression
* Implemented a **Stacking Regressor** where the meta-learner learns to combine base model predictions optimally.
* Evaluated the ensemble using **Root Mean Squared Error (RMSE)** on the test data.

### **PART D: Model Comparison and Evaluation**

* Compiled results from all models in a comparative RMSE table:

  * Linear Regression
  * Decision Tree (Baseline)
  * Bagging Regressor
  * Gradient Boosting Regressor
  * Stacking Regressor
* Identified the **Stacking Regressor** as the best-performing model with the lowest RMSE.
* Discussed improvements in terms of **bias-variance trade-off** and **model diversity**.

## 2. Folder Structure
```
.
├── main.ipynb      # The Jupyter Notebook with code
├── requirements.txt     # required libraries to run main.ipynb
├── .gitignore      # ignored filed from remote push
└── README.md       # This documentation file.
```
