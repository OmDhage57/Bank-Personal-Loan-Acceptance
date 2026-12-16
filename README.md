# Bank Personal Loan Modeling

**Machine Learning | Data Cleaning | Exploratory Data Analysis | Classification**

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Classification-green)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 1. Project Overview

The **Bank Personal Loan Modeling** project aims to predict whether a customer is likely to accept a personal loan offer from a bank.

The project uses customer demographic, financial, and banking information to develop machine learning classification models.

Logistic Regression and K-Nearest Neighbors (KNN) algorithms are implemented and evaluated to identify customers who are more likely to accept personal loans.

## 2. Project Objectives

- Understand customer banking data.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Identify important features affecting personal loan acceptance.
- Build machine learning classification models.
- Evaluate model performance using classification metrics.
- Compare Logistic Regression and KNN models.

## 3. Dataset Information

**Dataset Name:** Bank Personal Loan Modelling

**Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/ahmadrafiee/bank-personal-loan

The dataset contains customer-related information, including:

| Feature | Description |
|---|---|
| Age | Customer's age |
| Experience | Years of professional experience |
| Income | Annual income |
| Family | Family size |
| CCAvg | Average monthly credit card spending |
| Education | Education level |
| Mortgage | Mortgage value |
| Securities Account | Whether the customer has a securities account |
| CD Account | Whether the customer has a certificate of deposit account |
| Online | Whether the customer uses online banking |
| CreditCard | Whether the customer has a bank credit card |
| Personal Loan | Target variable (0 or 1) |

**Target Variable:**
- 0 – Customer did not accept the personal loan.
- 1 – Customer accepted the personal loan.

## 4. Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- KaggleHub
- Jupyter Notebook

## 5. Project Workflow

### Step 1: Dataset Loading
- Import the required Python libraries.
- Download and load the dataset using KaggleHub.
- Display the first five records.

### Step 2: Data Cleaning
- Remove unnecessary columns such as ID and ZIP Code.
- Convert CCAvg into a numerical format.
- Check dataset information and data types.
- Handle invalid or missing values where necessary.

### Step 3: Exploratory Data Analysis (EDA)
- Generate descriptive statistics.
- Calculate the correlation matrix.
- Visualize feature correlations using a heatmap.
- Generate pairplots for selected important features.
- Analyze relationships between customer characteristics and personal loan acceptance.

### Step 4: Data Preprocessing
- Separate independent and dependent variables.
- Split the dataset into training and testing sets.
- Apply StandardScaler for feature scaling.

### Step 5: Model Development

Two classification algorithms are implemented:

**1. Logistic Regression**
- Used for binary classification.
- Predicts whether a customer will accept a personal loan.

**2. K-Nearest Neighbors (KNN)**
- Classifies customers based on their nearest data points.
- Uses 5 nearest neighbors (K=5).

### Step 6: Model Evaluation

The following evaluation metrics are used:

- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1-Score
- Classification Report

## 6. Machine Learning Algorithms

| Algorithm | Purpose |
|---|---|
| Logistic Regression | Binary classification |
| K-Nearest Neighbors | Distance-based classification |

## 7. Expected Project Output

The project generates:

- Dataset summary and descriptive statistics.
- Correlation heatmap.
- Pairplot visualizations.
- Logistic Regression predictions.
- KNN predictions.
- Confusion matrices.
- Classification evaluation reports.

The model performance can be compared using accuracy, precision, recall, and F1-score.

## 8. Installation and Execution

### Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn kagglehub
```

### Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Navigate to the Project Folder

```bash
cd Bank-Personal-Loan-Modeling
```

### Run the Notebook

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Run the notebook cells sequentially.

**Note:** KaggleHub may require appropriate Kaggle access or authentication to download the dataset.

## 9. Applications

- Identifying potential personal loan customers.
- Customer segmentation.
- Banking marketing campaigns.
- Improving targeted loan offers.
- Supporting data-driven banking decisions.

## 10. Future Improvements

- Implement Random Forest classification.
- Try Decision Tree and Support Vector Machine algorithms.
- Perform hyperparameter tuning.
- Handle class imbalance using suitable techniques.
- Compare models using ROC-AUC.
- Improve prediction performance through feature selection.

## 11. Conclusion

This project demonstrates how machine learning can be applied to banking data to predict personal loan acceptance.

By performing data cleaning, exploratory data analysis, preprocessing, and classification, Logistic Regression and KNN models are developed and evaluated.

The project provides practical experience in Python-based data analysis and machine learning classification.

## 12. Author

**Project:** Bank Personal Loan Modeling

**Domain:** Data Science and Machine Learning

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

---

*This project is developed for educational and machine learning practice purposes.*
