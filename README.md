# Customer Segmentation and Classification

## 📖 Overview

This project develops an end-to-end machine learning pipeline for customer segmentation and classification using a large-scale beverage sales dataset. The workflow combines unsupervised learning to identify customer segments and supervised learning to classify customers into the discovered segments.

A sales transaction dataset containing approximately **9 million records** was transformed into a customer-level analytical dataset through customer aggregation and feature engineering. The processed dataset was then used to perform customer segmentation using **K-Means clustering**, followed by customer segment prediction using **Decision Tree** and **Random Forest** classifiers.

The project demonstrates how unsupervised and supervised machine learning can be integrated to generate actionable customer insights for data-driven business decision-making.

---

## 🎯 Business Problem

Businesses often collect millions of sales transactions but lack a clear understanding of customer purchasing behavior. Without meaningful customer segmentation, it becomes difficult to develop targeted marketing strategies, personalize promotions, and improve customer retention.

---

## 💡 Solution

This project transforms raw transaction data into a customer-level analytical dataset through customer aggregation, feature engineering, categorical encoding, feature scaling, and outlier treatment. Customer segments are identified using **K-Means clustering**, with **Principal Component Analysis (PCA)** applied to improve clustering quality. The resulting customer segments are then predicted using **Decision Tree** and **Random Forest** classification models.

---

## 📂 Dataset

- **Dataset:** Beverage Sales Transactions
- **Size:** Approximately **9 million transaction records**
- **Type:** Transactional sales data

---

## ⚙️ Machine Learning Workflow

```text
Raw Transaction Data
        │
        ▼
Exploratory Data Analysis (EDA)
(Data Structure Analysis,
Missing Value Analysis,
Feature Distribution,
Correlation Analysis)
        │
        ▼
Data Preprocessing
(Customer Aggregation,
Feature Engineering,
Categorical Encoding,
Feature Scaling,
IQR-Based Outlier Treatment)
        │
        ▼
K-Means Clustering
        │
        ▼
Principal Component Analysis (PCA)
        │
        ▼
Eight Customer Segments
        │
        ▼
Decision Tree &
Random Forest Classification
        │
        ▼
Model Evaluation
(Silhouette Score,
Accuracy,
Precision,
Recall,
F1-Score)
```

---

## 📊 Results

- Transformed approximately **9 million** sales transaction records into a customer-level analytical dataset.
- Improved the **Silhouette Score** from **0.55 to 0.90** using PCA before K-Means clustering.
- Identified **8 distinct customer segments** based on purchasing behavior.
- Achieved **100% classification accuracy** on the project test set using the Random Forest classifier.
- Received a **5-Star (Advanced)** evaluation from Dicoding for implementing clustering and classification models.

---

## 📁 Repository Structure

```text
customer-segmentation-classification/
│
├── README.md
├── requirements.txt
│
├── notebooks/
│   ├── clustering.ipynb
│   └── classification.ipynb
│
└── data/
    ├── clustering_dataset.csv
    └── classification_dataset.csv
```
