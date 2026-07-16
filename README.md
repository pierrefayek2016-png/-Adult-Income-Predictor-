# 📊 Adult Income Predictor: AI Capstone Project

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Machine%20Learning-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📋 Project Overview
This repository contains a complete end-to-end Machine Learning pipeline designed to predict whether an individual's income exceeds **$50K/year** based on 1994 US Census Data. This project serves as a comprehensive Capstone Project demonstrating proficiency in data preprocessing, exploratory data analysis (EDA), and algorithm evaluation.

## 🚀 Machine Learning Pipeline
The project systematically follows a standard Machine Learning workflow:
1. **Data Collection & Inspection:** Loading raw data and identifying data types.
2. **Data Cleaning:** Removing irrelevant/biased columns (`fnlwgt`, `education`, `race`) and eliminating duplicate rows.
3. **Exploratory Data Analysis (EDA):** Utilizing Correlation Heatmaps to identify feature relationships and Boxplots for outlier detection.
4. **Data Preprocessing:** Factorizing categorical variables into numerical formats and applying `StandardScaler` for feature scaling.
5. **Model Training & Evaluation:** Training multiple algorithms and evaluating them using Accuracy, Confusion Matrices, and Classification Reports.

## 🧠 Algorithms Deployed

### Suitable (Classification) Models:
* **Logistic Regression:** Used as the baseline. Demonstrated high stability with ~82% accuracy and zero overfitting.
* **Random Forest Classifier:** Our strongest model. Leveraged *Ensemble Learning (Bagging)* to achieve the highest testing accuracy (~85%).
* **Decision Tree Classifier:** Used to demonstrate the concept of *Overfitting* (achieved 98% training accuracy but dropped to 79% on testing data).
* **Naive Bayes (Gaussian):** Used to demonstrate the limitations of the *Independence Assumption* on highly correlated demographic data.

### Proof-of-Concept (Unsuitable) Models:
To demonstrate a deep understanding of algorithm applicability, the following models were intentionally tested to prove their unsuitability for categorical classification:
* **Linear Regression:** Outputs meaningless continuous numbers (MSE) instead of discrete classes.
* **K-Means Clustering:** An unsupervised model that fails to utilize the labeled target data.
* **Decision Tree Regressor & KNN Regressor:** Proves the critical difference between `Classifier` and `Regressor` libraries.

## 📈 Key Findings & Conclusion
* **Random Forest** proved to be the most capable algorithm for this dataset due to its ability to handle non-linear relationships via majority voting across multiple decision trees.
* **Logistic Regression** is highly recommended for production if computational speed and strict stability are prioritized over slight accuracy gains.
* **Overfitting vs. Underfitting:** The Decision Tree heavily overfitted the data, while Naive Bayes underfitted due to its naive mathematical assumptions.

## 🛠️ How to Use This Repository
1. Clone the repository:
   ```bash
   git clone https://github.com/YourUsername/Adult-Income-Predictor.git
   ```
2. Ensure you have the required libraries installed:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
3. Open `project (1).ipynb` in Jupyter Notebook or Google Colab and run all cells sequentially.

---
*This project was developed as a Capstone for an advanced Artificial Intelligence and Machine Learning track.*
