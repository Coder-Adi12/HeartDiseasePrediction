# Heart Disease Prediction System ❤️

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Library](https://img.shields.io/badge/Library-Scikit--Learn-orange)
![Status](https://img.shields.io/badge/Status-Completed-green)

## 📌 Project Overview
This project aims to predict the likelihood of a patient having heart disease based on various medical attributes (such as Age, Cholesterol levels, Chest Pain type, etc.).

The core focus of this project is a comparative analysis between two machine learning algorithms: **Logistic Regression** and **Decision Tree Classifier**, to determine which model performs better for this specific binary classification problem.

## 📂 Dataset Details
The dataset (`heart_train.csv`) consists of medical records with the following features:

* **Age**: Age of the patient
* **Sex**: Gender of the patient (M/F)
* **ChestPainType**: Type of chest pain (TA, ATA, NAP, ASY)
* **RestingBP**: Resting blood pressure (mm Hg)
* **Cholesterol**: Serum cholesterol (mm/dl)
* **FastingBS**: Fasting blood sugar (1 if > 120 mg/dl, 0 otherwise)
* **RestingECG**: Resting electrocardiogram results
* **MaxHR**: Maximum heart rate achieved
* **ExerciseAngina**: Exercise-induced angina (Y/N)
* **Oldpeak**: ST depression induced by exercise relative to rest
* **ST_Slope**: The slope of the peak exercise ST segment
* **HeartDisease**: Target variable (1: Heart Disease, 0: Normal)

## 🛠️ Technologies Used
* **Python**
* **Pandas** & **NumPy** (Data Manipulation)
* **Matplotlib** & **Seaborn** (Data Visualization/EDA)
* **Scikit-Learn** (Model Building & Evaluation)

## 📊 Methodology

1.  **Data Loading & Inspection**: Loaded the dataset and checked for null values and duplicates.
2.  **Exploratory Data Analysis (EDA)**: Visualized relationships between variables (e.g., Age vs. Heart Disease, Chest Pain distribution) using Heatmaps and Countplots.
3.  **Data Preprocessing**:
    * Handled categorical variables using Encoding (Label Encoding).
    * Scaled numerical features for better model performance.
4.  **Model Training**:
    * Split data into Training (80%) and Testing (20%) sets.
    * Trained **Logistic Regression**.
    * Trained **Decision Tree Classifier**.
5.  **Evaluation**: Compared models based on Accuracy, Confusion Matrix, and Classification Reports.

## 📈 Model Comparison & Results

I implemented and compared two models. The **Logistic Regression** model outperformed the Decision Tree in this scenario.

| Model | Accuracy Score | Precision (Class 1) | Recall (Class 1) | F1 Score |
| :--- | :--- | :--- | :--- | :--- |
| **Logistic Regression** | **85.37%** | 0.85 | 0.88 | 0.87 |
| **Decision Tree** | **76.19%** | 0.81 | 0.72 | 0.76 |

### Key Findings
* **Logistic Regression** achieved a higher accuracy (**~85%**) compared to the Decision Tree (**~76%**).
* The **Recall** for Logistic Regression (0.88) was also significantly better, which is crucial in medical diagnoses to minimize false negatives (missed diagnoses).

### Confusion Matrices For Logisitic Regression 
![Confusion Matrix Comparison](images/confusionmatrix.png)

### Confusion Matrices For Decision Tree
![Confusion Matrix Comparison](images/confusion.png)

### Comparison Diagram
![Comparison Diagram](images/comparison.png)

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone (https://github.com/Coder-Adi12/HeartDiseasePrediction.git)