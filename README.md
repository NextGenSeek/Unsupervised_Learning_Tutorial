# Unsupervised Learning Tutorial

This repository is a step-by-step machine learning tutorial exploring **unsupervised learning techniques** using a public COVID-19 symptom dataset.

Unlike supervised learning, unsupervised learning does **not** use the test result as the target during model training. Instead, it looks for hidden patterns, natural groupings, and structure within the data.

This repository demonstrates how clustering and dimensionality reduction can be used to better understand symptom-based healthcare datasets.

---

## Dataset

This project uses the public symptom screening dataset described in:

1. Zoabi, Y., Deri-Rozov, S. & Shomron, N. Machine learning-based prediction of COVID-19 diagnosis based on symptoms. *npj Digital Medicine* (2021)

Original data source:

https://github.com/nshomron/covidpred

For convenience, a copy of the dataset used in this tutorial is also provided in the `data/` folder of this repository.

---

## Methods Covered

### Clustering

- K-Means Clustering
- Hierarchical Clustering
- DBSCAN

### Dimensionality Reduction

- PCA (Principal Component Analysis)
- t-SNE
- UMAP *(optional)*

### Cluster Evaluation

- Silhouette Score
- Elbow Method
- Cluster Interpretation

---

## Tools Used
- Python
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

---

## Related Repository

Supervised version of this project: [Machine Learning Tutorial](https://github.com/NextGenSeek/Machine_Learning_Tutorial)

COVID Machine Learning Tutorial
(Logistic Regression, Random Forest, XGBoost, threshold tuning, model comparison)

---

## Independent tutorial project

This repository is an independent educational machine learning project. I was not involved in the original publication, dataset creation, or the authors’ analysis.

The dataset is reused here solely as a publicly available real-world example for learning purposes. All steps, including model selection, evaluation strategy, and interpretations presented in this repository are my own work and are separate from the methods used in the original paper.

The aim of this project is to demonstrate an end-to-end machine learning workflow using a realistic healthcare dataset.

## References

Zoabi, Y., Deri-Rozov, S., & Shomron, N. Machine learning-based prediction of COVID-19 diagnosis based on symptoms. npj Digital Medicine 4, 3 (2021).

GitHub repository containing the public dataset used in this tutorial: https://github.com/nshomron/covidpred/tree/master
