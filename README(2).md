# Breast Cancer Multi-Class Classification using Gene Expression Data (GSE45827)

## Project Overview

This repository contains a complete machine learning workflow for multi-class classification of breast cancer subtypes using the GSE45827 gene expression dataset.

The project includes:

- Exploratory Data Analysis (EDA)
- Principal Component Analysis (PCA)
- Training and comparison of five supervised classifiers
- Selection of the best-performing model
- Reproducible Scikit-Learn Pipeline
- Model serialization using Joblib
- Unsupervised clustering (K-Means and Agglomerative Clustering)
- Clustering evaluation using ARI and NMI

---

## Dataset

**GSE45827**

Classes included:

- Basal
- HER2
- Luminal A
- Luminal B
- Normal Breast Tissue

---

## Machine Learning Workflow

```text
Load Dataset
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Variance Threshold
      │
      ▼
StandardScaler
      │
      ▼
Principal Component Analysis
      │
      ▼
Train/Test Split
      │
      ▼
Train Five Models
      │
      ▼
Performance Comparison
      │
      ▼
Best Model Selection
      │
      ▼
Reproducible Pipeline
      │
      ▼
Save Model
      │
      ▼
Unsupervised Clustering
```

---

## Supervised Models

- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest
- Extra Trees
- Gaussian Naive Bayes

Evaluation metrics:

- Accuracy
- Precision
- Recall
- F1-score

---

## Unsupervised Models

- K-Means
- Agglomerative Clustering

Evaluation metrics:

- Adjusted Rand Index (ARI)
- Normalized Mutual Information (NMI)

---

## Repository Structure

```text
.
├── Proyecto_6.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── models/
├── data/
└── figures/
```

---

## Installation

```bash
git clone https://github.com/your_username/GSE45827_BreastCancer_Classification.git

cd GSE45827_BreastCancer_Classification

pip install -r requirements.txt

jupyter notebook
```

---

## Author

**Emiliano Bolaños Rivera**

Bachelor's Degree in Molecular Biology

Universidad Autónoma Metropolitana – Cuajimalpa

---

## License

Academic use only.
