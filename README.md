# DA5401 Assignment 7: Multi-Class Model Selection using ROC and Precision-Recall Curves

**Student Name:** Harshit Shukla  
**Roll Number:** DA25S003  

---

## 🧭 1. Objective

This assignment challenges you to apply and interpret **Receiver Operating Characteristic (ROC)** curves and **Precision-Recall Curves (PRC)** for model selection in a **multi-class classification** setting.

The goal is to classify **land cover types** from the **UCI Landsat Satellite dataset (6 classes)**.

We compare a diverse set of classifiers — including both high- and low-performing models — using **One-vs-Rest (OvR)** ROC and PRC analysis to determine the best and worst models based on performance across decision thresholds.

---

## ⚙️ 2. Methodology

The analysis is divided into four main parts, plus an optional “Brownie Points” section.

---

### 🧩 Part A: Data Preparation and Baseline

- **Load and Prepare Data:**  
  Load the Landsat dataset and standardize the features.

- **Train/Test Split:**  
  Split the dataset into training and test sets.

- **Train Models:**  
  Train one instance of each of the six model classes:
  - K-Nearest Neighbors (KNN)
  - Decision Tree Classifier
  - Dummy Classifier (`strategy='prior'`)
  - Logistic Regression
  - Gaussian Naive Bayes
  - Support Vector Machine (SVC, `probability=True`)

- **Baseline Evaluation:**  
  Compute and compare:
  - Overall Accuracy  
  - Weighted F1-Score  

---

### 📈 Part B: ROC Analysis for Model Selection

- **ROC Calculation:**  
  Apply the **One-vs-Rest (OvR)** approach to generate ROC curves and compute AUC scores in a multi-class context.

- **Plotting ROC:**  
  Plot **macro- or weighted-averaged OvR ROC curves** for all trained models on a single plot.

- **ROC Interpretation:**  
  - Identify the model with the **highest macro-averaged AUC**.  
  - Identify any model with **AUC < 0.5**, explaining what this implies.

---

### 📊 Part C: Precision-Recall Curve (PRC) Analysis

- **PRC Calculation:**  
  Discuss why PRC is often more suitable than ROC when dealing with **imbalanced datasets**.

- **Plotting PRC:**  
  Plot **macro- or weighted-averaged OvR PRC curves** for all trained models.

- **PRC Interpretation:**  
  - Identify the model with the **highest Average Precision (AP)**.  
  - Analyze the behavior of the **worst-performing model’s** PRC curve.

---

### 🧠 Part D: Final Recommendation

- **Synthesis:**  
  Compare model rankings based on:
  - Weighted F1-Score  
  - ROC-AUC  
  - PRC-AP  

  Discuss any discrepancies or trade-offs.

- **Recommendation:**  
  Recommend the **single best model** based on comprehensive curve analysis and justify your choice.

---

### 🌟 Brownie Points Task (Optional)

- **Advanced Models:**  
  Include:
  - `RandomForestClassifier`  
  - `XGBClassifier`

- **Poor Model Demonstration:**  
  Experiment with a weak model such as `DummyClassifier(strategy='stratified')` to demonstrate **AUC < 0.5** behavior.

---
```
## 📁 3. File Structure
.
├── da25s003.ipynb      # The Jupyter Notebook with all code, visualizations, and analysis
└── README.md               # This documentation file.
└── Dataset/                   # Folder for datasets (if any)
└── Plots/                    # Plots generated during analysis
```
---

## 📦 4. Python Libraries Required

- `scikit-learn` — Models, metrics, and preprocessing  
- `matplotlib` — Plotting  
- `pandas` — Data handling  
- `numpy` — Numerical operations  
- `seaborn` — Enhanced visualizations  
- `xgboost` — For Brownie Points task  

---

**© Harshit Shukla | DA5401 | 2025**
