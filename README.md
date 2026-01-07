# Employee Attrition Prediction Using Machine Learning

This project was created as part of my **Research Work in Machine Learning**, focusing on predicting employee attrition and identifying the key factors influencing workforce turnover.

## Introduction

Employee attrition refers to the voluntary or involuntary resignation of employees from an organization. High attrition rates can negatively impact an organization’s productivity, financial stability, and overall workforce balance. Organizations invest significant time and resources in hiring and training employees, making attrition a critical issue that requires proactive analysis and mitigation.

The objective of this research is to **predict employee attrition** and **analyze the major factors contributing to an employee leaving an organization**. Various supervised machine learning classification models were trained and evaluated using performance metrics such as **accuracy, precision, recall, and F1 score**. In addition, exploratory data analysis and feature importance techniques were used to gain insights into the key drivers of attrition. The outcomes of this study can help organizations design effective employee retention strategies.

## Methodology

The overall workflow adopted in this research is illustrated below:

![Methodology Flowchart](./Images/Flowchart.png)

#### Machine Learning Models

A total of **nine supervised machine learning classification models** were trained and evaluated:

1. Logistic Regression  
2. Naive Bayes  
3. Decision Tree  
4. Random Forest  
5. AdaBoost  
6. Support Vector Machine  
7. Linear Discriminant Analysis  
8. Multilayer Perceptron  
9. K-Nearest Neighbors  

#### Datasets

To address class imbalance and analyze model robustness, experiments were conducted on **six different dataset variants**:

1. Imbalanced Dataset  
2. Undersampled Dataset  
3. Oversampled Dataset  
4. Dataset with PCA  
5. Undersampled Dataset with PCA  
6. Oversampled Dataset with PCA  

To obtain optimal performance, **hyperparameter tuning** was performed using **RandomSearchCV** and **GridSearchCV**. Additionally, **5-fold cross-validation** was applied on the training data. Since accuracy can be a biased metric in attrition prediction, model evaluation was carried out using **accuracy, precision, recall, and F1 score**. Model interpretability was supported through appropriate visualizations and feature importance analysis.

## Dataset

The dataset used in this research is the **IBM Employee Attrition Dataset** obtained from Kaggle:  
https://www.kaggle.com/pavansubhasht/ibm-hr-analytics-attrition-dataset

- Number of records: **1470**
- Number of features: **35**
- Feature types: Numerical and categorical  

A sample row from the dataset is shown below:

<img src="Images/SampleRow.png" height="400">

## Results

The performance comparison of different machine learning models across multiple dataset variants is shown below:

<img src="Images/Table2.png" height="300">

<img src="Images/Table3.png" height="300">

<img src="Images/Table4.png" height="300">

The figure below shows feature importance obtained from the **Random Forest model trained on the oversampled dataset**. The most influential features were **MonthlyIncome**, followed by **OverTime** and **Age**, while **PerformanceRating**, **Gender**, and **BusinessTravel** contributed the least to attrition prediction.

<img src="Images/FeatureImportance.png" height="500">

#### Best Performing Model

The best performance was achieved by the **Random Forest model with PCA and Oversampling**, which obtained:

- **Accuracy:** 99.2%  
- **Precision:** 98.6%  
- **Recall:** 99.8%  
- **F1 Score:** 99.2%  

These results demonstrate the effectiveness of ensemble learning combined with dimensionality reduction and data balancing techniques for employee attrition prediction.

## Instructions to Run

The Jupyter Notebook can be executed either using **Google Colab** or locally via **Anaconda Navigator**.

**Steps to run using Google Colab:**
1. Upload the dataset  
2. Click on **Runtime → Run all** or **Restart and Run all**

## Libraries Used

1. [NumPy](https://numpy.org/)  
2. [Pandas](https://pandas.pydata.org/)  
3. [Matplotlib](https://matplotlib.org/)  
4. [Seaborn](https://seaborn.pydata.org/)  
5. [Scikit-learn](https://scikit-learn.org/stable/index.html)
