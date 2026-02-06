# Medical-Diagnosis-System-using-Machine-Learning


# ❤️ Heart Disease Classification using K-Nearest Neighbors (KNN)

## 📌 Project Overview
This project focuses on predicting the presence of heart disease using machine learning techniques.  
The objective is to build a reliable classification model using the K-Nearest Neighbors (KNN) algorithm after performing thorough data preprocessing, exploratory data analysis (EDA), feature engineering, and hyperparameter tuning.

The workflow includes data cleaning, feature selection, model optimization, and performance evaluation to achieve high classification accuracy.

---

## 🎯 Objectives
- Perform exploratory data analysis to understand patterns in heart disease data
- Clean and preprocess the dataset
- Select relevant features for model training
- Apply KNN classification algorithm
- Perform hyperparameter tuning for optimal performance
- Evaluate the model using various performance metrics

---

## 📂 Dataset
- Dataset used: Heart Disease Dataset
- Type: Structured tabular medical dataset
- Target Variable: Presence of heart disease (0 = No Disease, 1 = Disease)

### Features include:
- Age
- Sex
- ChestPainType
- RestingBP
- Cholesterol
- FastingBS
- RestingECG
- MaxHR
- ExerciseAngina
- Oldpeak
- ST_Slope
- HeartDisease

---

## 🔎 Exploratory Data Analysis (EDA)
EDA was performed to understand the dataset characteristics and relationships between variables:

- Distribution analysis of numerical features
- Count plots for categorical variables
- Correlation analysis
- Detection of class imbalance
- Outlier and anomaly inspection
- Feature relationship visualization

Insights from EDA helped in:
- Understanding important predictors
- Identifying redundant or weak features
- Designing preprocessing steps

---

## 🧹 Data Cleaning & Preprocessing
The following preprocessing steps were applied:

- Handling missing values
- Encoding categorical variables
- Converting data types
- Feature scaling / normalization
- Removing duplicates
- Data consistency checks
- Creating dummy variables using one-hot encoding

---

## 🎯 Feature Selection
Feature selection was done to improve model performance and reduce noise:

- Correlation analysis
- Removal of redundant features
- Selection of medically relevant attributes
- Dimensionality reduction where necessary

Benefits:
- Improved model accuracy
- Reduced overfitting
- Faster training time

---

## 🤖 Model Used – KNN Classifier
The K-Nearest Neighbors (KNN) algorithm was used for classification.

### Why KNN?
- Simple and effective algorithm
- Works well with structured datasets
- Non-parametric and easy to interpret
- Suitable for medical classification problems

---

## ⚙️ Hyperparameter Tuning
Hyperparameter tuning was performed using GridSearchCV to find the optimal model parameters.

### Tuned Parameters:
- Number of neighbors (n_neighbors)
- Distance metric (metric)
- Weight function (weights)

Cross-validation was used to ensure model generalization.

---

## 📊 Model Evaluation
The model was evaluated using multiple metrics:

- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1-Score
- Classification Report

Performance evaluation ensured:
- Balanced performance across classes
- Reliable disease prediction

---

## 📈 Results
- Optimized KNN model achieved strong classification performance
- Improved accuracy after hyperparameter tuning
- Feature selection enhanced prediction quality
- Preprocessing significantly reduced noise and improved stability

**Final Accuracy:** 84%

---

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 🔮 Future Improvements
- Try advanced models (Random Forest, XGBoost)
- Deploy using Streamlit or FastAPI
- Perform feature engineering using domain knowledge
- Handle class imbalance using SMOTE
- Build real-time prediction system

---
