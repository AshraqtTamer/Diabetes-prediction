# Diabetes Prediction using Decision Tree Classification

This project implements a machine learning model to predict the likelihood of diabetes in patients based on specific medical diagnostic measurements. It utilizes the **Decision Tree Classifier** to provide an interpretable and accurate classification system.

---

## 📌 Project Overview

The primary objective of this project is to build a predictive model that classifies whether a patient has diabetes (`Outcome: 1`) or not (`Outcome: 0`). The workflow includes data loading, feature selection, splitting the data for training/testing, and evaluating model accuracy.

## 📊 Dataset

The model is trained on a diabetes dataset containing several medical predictor variables and one target variable:

* **Features:** Glucose, Blood Pressure, Skin Thickness, Insulin, BMI, Diabetes Pedigree Function, Age, etc.
* **Target:** `Outcome` (0 for non-diabetic, 1 for diabetic).

## 🛠️ Tech Stack

* **Pandas & NumPy:** For data manipulation and structural analysis.
* **Matplotlib & Seaborn:** For data visualization (correlation heatmaps, distributions).
* **Scikit-Learn:** * `DecisionTreeClassifier`: The core machine learning model.
* `train_test_split`: To divide data into training and evaluation sets.
* `metrics`: For calculating accuracy and performance reports.



---

## 🚀 Model Implementation

### 1. Data Preprocessing

The dataset is loaded and split into features () and the target labels (). The `Outcome` column is dropped from the feature set to ensure the model doesn't "cheat" during training.

### 2. Training and Testing

The data is split using an 80/20 ratio:

* **Training Set (80%)**: Used to teach the model patterns in medical data.
* **Test Set (20%)**: Used to evaluate how well the model generalizes to new, unseen patients.

### 3. Classification

A **Decision Tree Classifier** is employed. This model works by creating a tree-like structure of "yes/no" questions based on feature thresholds (e.g., "Is Glucose > 140?").

## 📈 Evaluation

The model's performance is measured using the **Accuracy Score**. The project calculates the percentage of correct predictions out of the total test cases to determine the model's reliability.

```python
# Sample output format
Accuracy: 72.07792207792207

```

## ⚙️ How to Run

1. Ensure you have the `diabetes_dataset.csv` in the correct path.
2. Install dependencies: `pip install pandas scikit-learn seaborn matplotlib`
3. Run the script to train the model and see the accuracy output.

---
