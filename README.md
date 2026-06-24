# 💰 Loan Approval Prediction System

A Machine Learning project that predicts whether a loan application will be approved based on applicant financial and demographic information. The project follows a complete machine learning workflow including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, and performance evaluation.

🏆 **Best Accuracy Achieved: 86.5%**

---

## 📌 Project Overview

Loan approval is one of the most important decisions made by financial institutions. Evaluating applications manually can be time-consuming and prone to human error.

This project leverages Machine Learning algorithms to predict whether a loan application is likely to be approved based on factors such as applicant income, credit score, debt-to-income ratio, employment status, education level, and other financial indicators.

The goal is to assist financial institutions in making faster and more accurate lending decisions.

---

## 🚀 Features

- Data Cleaning and Preprocessing
- Missing Value Handling
- Exploratory Data Analysis (EDA)
- Feature Encoding
- Feature Scaling
- Correlation Analysis
- Loan Approval Prediction
- Multiple Machine Learning Models
- Performance Evaluation and Comparison

---

## 📊 Dataset Features

The dataset includes applicant-related information such as:

- Applicant Income
- Credit Score
- Loan Amount
- Debt-to-Income Ratio (DTI)
- Employment Status
- Education Level
- Marital Status
- Gender
- Property Area
- Loan Purpose

### Target Variable

- Loan Approved (Yes/No)

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

---

## 🔧 Data Preprocessing

The following preprocessing techniques were applied:

### Missing Value Handling

- Numerical Features → Mean Imputation
- Categorical Features → Most Frequent Imputation

### Feature Encoding

- Label Encoding
- One-Hot Encoding

### Feature Scaling

- StandardScaler

---

## 📈 Exploratory Data Analysis

EDA was performed to understand the dataset and identify important patterns.

### Visualizations

- Loan Approval Distribution
- Gender Distribution
- Employment Status Analysis
- Education Level Analysis
- Income Distribution
- Credit Score Distribution
- Loan Amount Distribution
- Correlation Heatmap
- Boxplots for Numerical Features

---

## 🤖 Machine Learning Models Used

### 1. Logistic Regression

A linear classification algorithm used as the primary baseline model.

### 2. Gaussian Naive Bayes

A probabilistic classifier based on Bayes' Theorem.

### 3. K-Nearest Neighbors (KNN)

A distance-based classification algorithm.

---

## 📊 Model Performance

| Model | Accuracy | Precision | Recall | F1 Score |
|---------|---------|---------|---------|---------|
| Logistic Regression | 86.5% | 78.33% | 77.05% | 77.69% |
| Gaussian Naive Bayes | 86.5% | 80.36% | 73.77% | 76.92% |
| K-Nearest Neighbors (KNN) | 76.0% | 62.75% | 52.46% | 57.14% |

---

## 🏆 Best Performing Model

Both Logistic Regression and Gaussian Naive Bayes achieved the highest accuracy of **86.5%**.

However, Logistic Regression provided the most balanced performance across Precision, Recall, and F1 Score, making it the preferred model for loan approval prediction.

### Logistic Regression Metrics

- Accuracy: 86.5%
- Precision: 78.33%
- Recall: 77.05%
- F1 Score: 77.69%

---

## 📈 Key Insights

- Credit Score significantly influences loan approval decisions.
- Applicant Income plays a major role in approval probability.
- Logistic Regression and Naive Bayes outperformed KNN.
- Proper preprocessing and feature engineering improved model performance.
- The final model achieved an accuracy of **86.5%**.

---

## 🔄 Project Workflow

1. Data Collection
2. Data Cleaning
3. Missing Value Handling
4. Exploratory Data Analysis
5. Feature Engineering
6. Feature Scaling
7. Model Training
8. Model Evaluation
9. Loan Approval Prediction

---

## 📂 Project Structure

Loan-Approval-Prediction/

├── Loan_Approval_Prediction.ipynb

├── dataset.csv

├── README.md

└── requirements.txt

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Loan-Approval-Prediction.git
```

Navigate to the project directory:

```bash
cd Loan-Approval-Prediction
```

Install required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

---

## 🔮 Future Improvements

- Random Forest Classifier
- XGBoost Classifier
- Hyperparameter Tuning
- Cross Validation
- Model Deployment using Flask
- Real-Time Prediction API
- Streamlit Dashboard

---

## 👨‍💻 Author

**Rishitha Koganti**

Computer Science Student | Machine Learning Enthusiast | Full Stack Developer

### Skills

- Python
- Java
- JavaScript
- React.js
- Node.js
- Express.js
- MongoDB
- Machine Learning
- Data Analysis

---

## ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub.

Your support helps motivate future improvements and open-source contributions.
