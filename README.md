# Customer Segmentation and Classification

## 📖 Overview

This project develops an end-to-end machine learning pipeline for customer segmentation and classification using a large-scale beverage sales dataset. The workflow combines **unsupervised learning** to discover customer segments and **supervised learning** to classify customers into the identified segments.

A sales transaction dataset containing approximately **9 million records** was transformed into a customer-level analytical dataset through customer aggregation and feature engineering. The processed dataset was then used to perform customer segmentation using **K-Means clustering**, followed by customer segment prediction using **Decision Tree** and **Random Forest** classifiers.

The project demonstrates how unsupervised and supervised machine learning can be integrated to generate actionable customer insights for data-driven business decision-making.

---

## 🎯 Objectives

- Transform raw transaction data into a customer-level analytical dataset.
- Identify meaningful customer segments using K-Means clustering.
- Improve clustering quality through Principal Component Analysis (PCA).
- Build classification models capable of predicting customer segment membership.

---

## 📂 Dataset

- Dataset: Beverage Sales Transactions
- Size: Approximately **9 million transaction records**
- Type: Transactional sales data

---

## ⚙️ Methodology

```
Raw Transaction Data
        │
        ▼
Data Preprocessing
(Customer Aggregation, Feature Engineering,
Encoding, Feature Scaling, Outlier Treatment)
        │
        ▼
K-Means Clustering
        │
        ▼
Principal Component Analysis (PCA)
        │
        ▼
Customer Segments
        │
        ▼
Decision Tree & Random Forest Classification
        │
        ▼
Performance Evaluation
```

---

## 📊 Results

- Transformed approximately **9 million transaction records** into a customer-level analytical dataset.
- Improved the **Silhouette Score** from **0.55** to **0.90** using PCA.
- Identified **8 distinct customer segments** through K-Means clustering.
- Achieved **100% classification accuracy** on the test set using the Random Forest model.

---

## 📁 Repository Structure

```
customer-segmentation-classification/

├── notebooks/
│   ├── clustering.ipynb
│   └── classification.ipynb
│
├── data/
│   ├── clustering_dataset.csv
│   └── classification_dataset.csv
│
├── README.md
└── requirements.txt
```

---

## 🚀 How to Run

1. Open `clustering.ipynb`.
2. Execute all preprocessing and clustering steps.
3. Run `classification.ipynb`.
4. Train the Decision Tree and Random Forest models.
5. Evaluate model performance.

---

## 🛠 Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## 📄 Author

**Carmen Emanuela Dwiva Lisapaly**

Bachelor of Computer Science (Information Systems)

Sam Ratulangi University
