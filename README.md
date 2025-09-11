# DA5401: Assignment 3
**Addressing Class Imbalance with Clustering and Resampling**

**Course:** DA5401  
**Topic:** Credit Card Fraud (highly imbalanced)  

* **Name:** Harshit Shukla 
* **Roll No:** DA25S003


### Documentation of the code:
* **Data Exploration and Preprocessing:**
    - Load the dataset and check for missing values.
    - Analyze the class distribution to understand the imbalance.
    - Standardize the features for better clustering performance.
    - Split the data into features (X) and target (y).

* **Baseline Model Training:**
    - Trained model on unbalanced data using Logistic Regression.
    - Evaluated using accuracy, precision, recall, and F1-score.

* **Data Generation and Resampling:**
    - Smote: Synthetic Minority Over-sampling Technique to generate synthetic samples for the minority class.
    - CBO: Cluster-Based Oversampling to create synthetic samples based on clustering.
    - CBU: Cluster-Based Undersampling to reduce the majority class based on clustering.

* **Model Training on Resampled Data:**
    - Trained Logistic Regression models on datasets balanced using Smote, CBO, and CBU.
    - Evaluated each model using the same metrics as the baseline.

* **Model Comparison:**
    - Compared the performance of models trained on unbalanced data and resampled data.
    - Visualized the results using bar plots for better understanding.

* **Conclusion & Recommendation:**
    - Summarized the findings and effectiveness of each resampling technique in addressing class imbalance.

Folder Structure:
```.
├── model_summary.csv        # CSV file summarizing model performance
├── A3_da25s003.ipynb          # Main Jupyter Notebook
├── Dataset                     # Folder containing the dataset
│   └── creditcard.csv         # Credit Card Fraud Dataset
├── Visuals                     # Folder to save confusion matrix images 
│   ├── confusion_matrix_baseline.png
│   ├── confusion_matrix_cbo.png
│   ├── confusion_matrix_cbu.png
│   ├── confusion_matrix_smote.png
├── .gitignore                  # Git ignore file
└── README.md                   # This README file