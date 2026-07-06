# Breast Cancer Multi-Class Classification using Gene Expression Data (GSE45827)

## 📖 Project Overview

This project implements supervised and unsupervised machine learning techniques to classify breast cancer subtypes using gene expression data from the **GSE45827** dataset.

The workflow includes data preprocessing, dimensionality reduction with Principal Component Analysis (PCA), training multiple classification models, selecting the best-performing model, building a reproducible machine learning pipeline, and evaluating clustering algorithms.

---

## 🎯 Objectives

- Perform exploratory data analysis (EDA).
- Apply Principal Component Analysis (PCA).
- Train five supervised machine learning models.
- Compare models using multiple evaluation metrics.
- Select the best classifier.
- Build a reproducible Scikit-Learn Pipeline.
- Save the trained model for future predictions.
- Train two unsupervised clustering algorithms.
- Compare clustering performance using ARI and NMI.

---

## 📂 Dataset

**Dataset:** GSE45827

The dataset contains gene expression profiles from:

- Basal
- HER2
- Luminal A
- Luminal B
- Normal breast tissue

---

## 🛠 Technologies

- Python 3
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Seaborn
- Joblib
- Jupyter Notebook

---

## 📊 Machine Learning Workflow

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
Standardization
      │
      ▼
Principal Component Analysis (PCA)
      │
      ▼
Train/Test Split
      │
      ▼
Five Classification Models
      │
      ▼
Model Comparison
      │
      ▼
Best Model Selection
      │
      ▼
Reproducible Pipeline
      │
      ▼
Model Export (.pkl)
      │
      ▼
Unsupervised Clustering
```

---

## 🤖 Supervised Models

The following classifiers were evaluated:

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

## 📈 Unsupervised Models

- K-Means
- Agglomerative Clustering

Evaluation metrics:

- Adjusted Rand Index (ARI)
- Normalized Mutual Information (NMI)

---

## 🧬 Reproducible Pipeline

The final model consists of:

- VarianceThreshold
- StandardScaler
- PCA
- Logistic Regression

The pipeline can be reused on unseen gene expression datasets.

---

## 📁 Repository Structure

```text
.
├── Proyecto 6.ipynb
├── README.md
├── .gitignore
├── Modelo_LogisticRegression_GSE45827.pkl
├── data/
│   └── GSE45827_expression_matrix_transposed.csv
└── figures/
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/your_username/GSE45827_BreastCancer_Classification.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

---

## 👨‍💻 Author

**Emiliano Bolaños Rivera**

Bachelor's Degree in Molecular Biology

Universidad Autónoma Metropolitana – Cuajimalpa

---

## 📄 License

This repository was developed for academic purposes.
