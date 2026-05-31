# 🧠 AIML-Internship-Week6-SyedAliTariq

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3+-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Ready-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-2ea44f?style=for-the-badge)

> **AI/ML Internship Program — Week 6 of 8**  
> **Unsupervised Learning & Model Tuning**  
> **Name:** Syed Ali Tariq | **Date:** 31 May 2026 | **Internship:** Digitech Offerings  
> **Instructor:** Zain Ul Abideen

---

## 📌 Project Overview

This project applies four unsupervised learning algorithms to the **Mall Customer Segmentation** dataset to discover natural customer groupings without labelled data. The full pipeline covers data preparation, dimensionality reduction, hyperparameter tuning via GridSearchCV, and a professional written analysis.

---

## 📊 Dataset

| Property | Detail |
|---|---|
| **Source** | [Kaggle — Mall Customer Segmentation](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial) |
| **Rows** | 200 |
| **Columns** | 5 (CustomerID, Genre, Age, Annual Income, Spending Score) |
| **Target** | None — Unsupervised |
| **Primary Features** | Annual Income (k$), Spending Score (1–100) |
| **Extended Features** | + Age (for PCA & GridSearchCV) |

---

## 🤖 Algorithms Applied

| Algorithm | Best Silhouette | Notes |
|---|---|---|
| **K-Means (K=5)** | ✅ Best | Elbow + Silhouette confirmed K=5 |
| **PCA + K-Means** | Comparable | 3→2 dims via PCA before clustering |
| **Hierarchical (Ward)** | Strong | Ward linkage outperformed all others |
| **DBSCAN** | Variable | Noise-aware; best params from grid search |
| **GridSearchCV Pipeline** | Tuned | PCA n_components + K jointly optimised |

---

## 🗂️ Repository Structure

```
AIML-Internship-Week6-SyedAliTariq/
│
├── Week6_SyedAliTariq.ipynb     # Main notebook — all 18 steps
├── week6_dashboard.png          # 6-chart clustering dashboard (dpi=150)
├── week6_best_model.pkl         # Saved best pipeline (joblib)
└── README.md                    # This file
```

---

## 📓 Notebook Structure — 18 Steps

### Part A — Data Preparation, EDA & K-Means Baseline
| Step | Description |
|---|---|
| 1 | Environment setup, library imports, dataset loading & pairplot |
| 2 | EDA — histograms, scatter plots, correlation heatmap, boxplots |
| 3 | Feature scaling with StandardScaler — before/after comparison |
| 4 | `evaluate_clustering()` & `plot_clusters()` utility functions |
| 5 | K-Means baseline (K=5) — cluster profiles & centroid analysis |

### Part B — Elbow Analysis, PCA, Hierarchical & DBSCAN
| Step | Description |
|---|---|
| 6 | Elbow method & Silhouette analysis — finding optimal K (2–12) |
| 7 | K-Means visualisation — 4-panel plot + Silhouette analysis chart |
| 8 | PCA — Scree plot, biplot, explained variance comparison |
| 9 | Hierarchical clustering — dendrograms for all 4 linkage methods |
| 10 | DBSCAN — k-distance graph + eps/min_samples grid search |
| 11 | Full algorithm comparison table + 2×2 cluster scatter grid |

### Part C — Evaluation, Comparison & GridSearchCV
| Step | Description |
|---|---|
| 12 | Silhouette analysis — 2×2 grid for all 4 algorithms |
| 13 | Bootstrap stability — 20-run variance analysis |
| 14 | GridSearchCV Pipeline — PCA + K-Means systematic tuning |
| 15 | PCA vs t-SNE dimensionality reduction comparison |

### Part D — Dashboard, Profiles & Written Report
| Step | Description |
|---|---|
| 16 | 6-chart clustering dashboard saved as `week6_dashboard.png` |
| 17 | Cluster profiles (mean/median/min/max), radar chart, model save |
| 18 | Written analysis report — 7 sections |

---

## 🗺️ Clustering Dashboard

![Clustering Dashboard](week6_dashboard.png)

---

## 👥 Customer Segments Identified

| Segment | Avg Income | Avg Spending | Profile |
|---|---|---|---|
| 🏷️ Premium Shoppers | High | High | Prime upsell targets |
| 💼 High-Value Youth | High | High | Brand-loyal early adopters |
| ⚖️ Balanced Spenders | Mid | Mid | Core customer base |
| 💰 Frugal Mid-Agers | Low | Low | Budget-conscious shoppers |
| 🎯 Budget Seniors | Low | High | Impulse buyers — retention targets |

---

## 🔑 Key Business Insight

> **High Income + High Spending Score** customers (Cluster 4) represent the highest lifetime value segment and should be the primary target for premium loyalty programs and exclusive offers.

---

## 🛠️ Tools & Libraries

```python
scikit-learn >= 1.3    # KMeans, PCA, AgglomerativeClustering, DBSCAN, Pipeline, GridSearchCV
numpy >= 1.24          # Array math
pandas >= 2.0          # Data manipulation
matplotlib >= 3.7      # Visualisation
seaborn >= 0.12        # Statistical plots
scipy >= 1.11          # Hierarchical linkage, dendrograms
joblib                 # Model serialisation
```

---

## 🚀 How to Run

1. Open [Google Colab](https://colab.research.google.com)
2. Upload `Week6_SyedAliTariq.ipynb`
3. Run all cells (`Runtime → Run all`)
4. When prompted in **Step 1**, upload `Mall_Customers.csv`
5. Dashboard and model files auto-download at the end

---

## 📈 Results Summary

| Metric | K-Means | HC-Ward | PCA+KMeans | DBSCAN |
|---|---|---|---|---|
| **Silhouette ↑** | Best | Strong | Comparable | Variable |
| **Davies-Bouldin ↓** | Low | Low | Low | Moderate |
| **Calinski-Harabasz ↑** | High | High | High | — |
| **Noise Points** | 0 | 0 | 0 | Detected |

---

## 📝 Written Report Sections

1. Executive Summary
2. Feature Engineering Impact
3. Model-by-Model Analysis
4. Regularization Insights
5. Residual Analysis Findings
6. Best Model Recommendation
7. Reflection

---

## 👤 Author

**Syed Ali Tariq**  
AI/ML Internship — Digitech Offerings  
Week 6 of 8 | 31 May 2026

---

*Part of the AI/ML Internship Program led by **Zain Ul Abideen** — AI/ML Engineer & Educator*
