# Telco Customer Churn Analysis and Prediction

## 1. Project Overview

This project focuses on analyzing customer churn in the telecommunications industry and developing machine learning models to predict customers who are likely to discontinue their services.

The goal is to identify important churn patterns, understand customer behavior, and build a predictive model that can help businesses improve customer retention.

## 2. Business Problem

Customer churn can negatively affect business revenue and growth.

Telecommunication companies need to identify customers who are likely to leave so they can take preventive actions, improve customer satisfaction, and strengthen customer relationships.

This project uses historical customer data to address this business problem through data analysis and machine learning.

## 3. Dataset Overview

- Total records: 7,043 customers
- Total features: 21
- Target variable: `Churn`
- Prediction task: Binary Classification

## 4. Technologies and Libraries

| Category | Tools |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Development Environment | Jupyter Notebook |

## 5. Project Workflow

1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Customer churn visualization
5. Feature encoding and preparation
6. Training and testing data preparation
7. Machine learning model development
8. Model comparison
9. Class imbalance handling
10. Hyperparameter tuning
11. Model evaluation
12. Business recommendations

## 6. Machine Learning Models

The following models were developed and evaluated:

- Logistic Regression
- Balanced Logistic Regression
- Random Forest
- Balanced Random Forest
- Tuned Random Forest

## 7. Final Model Selection

**Selected Model: Balanced Logistic Regression**

The Balanced Logistic Regression model was selected because identifying customers who are likely to churn was the primary business objective.

### Model Performance

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 73.39% |
| Churn Precision | 49.92% |
| Churn Recall | 79.68% |
| Churn F1-Score | 61.38% |
| ROC-AUC | 84.18% |

### Key Finding

The model identifies approximately 79.68% of actual churn customers in the test dataset.

This makes it useful for identifying potential churners. However, its precision indicates that some customers predicted to churn may actually stay. Further improvements could reduce these false-positive predictions.

## 8. Business Recommendations

Based on the analysis, businesses could:

- Identify customers with a high probability of churn.
- Develop targeted customer retention campaigns.
- Monitor customer contract and payment behavior.
- Improve customer support and service quality.
- Regularly monitor model performance and update the model when new data becomes available.

## 9. Limitations and Future Improvements

- Improve churn prediction precision.
- Reduce false-positive predictions.
- Explore additional machine learning algorithms.
- Experiment with different classification thresholds.
- Validate model performance on new customer data.

## 10. Project File

**Jupyter Notebook:** [Telco Customer Churn Analysis.ipynb](./Telco%20Customer%20Churn%20Analysis.ipynb)

The notebook contains the complete data analysis, visualizations, preprocessing, model development, hyperparameter tuning, and evaluation.

---

**Project Status:** Completed  
**Project Category:** Data Science | Machine Learning | Classification
