# 🍔 Food Delivery Churn Analysis — DMBI Project

**Business Intelligence & Data Mining — predicting why customers leave, and what keeps them ordering.**

[![Jupyter](https://img.shields.io/badge/Notebooks-3_Deep_Dives-DA5B0B?style=for-the-badge&logo=jupyter&logoColor=white)](notebooks/)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11+-0A0A23?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![SMOTE](https://img.shields.io/badge/SMOTE-Balanced-FF6F00?style=for-the-badge)](#-handling-imbalanced-data)
[![SHAP](https://img.shields.io/badge/SHAP-Explainable-00BCD4?style=for-the-badge)](#-model-evaluation--explainability)
[![License: MIT](https://img.shields.io/badge/License-MIT-0A0A23?style=for-the-badge)](LICENSE)

---

## 📊 The Problem

Customer churn in online food delivery is expensive. Acquiring a new customer costs **5–7× more** than retaining an existing one. This project dives into **388 survey responses** from urban Indian food delivery users to answer:

> **What drives customers away — and what can businesses do about it?**

---

## 📈 Key Insights at a Glance

| Metric | Value |
|--------|:-----:|
| Overall churn rate | **22.4%** |
| Highest churn segment | Income ₹25k–50k (**39.1%**) |
| Highest churn occupation | Self‑Employed (**37.0%**) |
| Lowest churn occupation | Student (**11.1%**) |
| Most critical retention factor | **Ease & Convenience** (r = −0.609) |
| Biggest barrier | Health Concern (3.28/5 avg) |

---

## 🔬 Methodology Pipeline

```
┌──────────────┐    ┌────────────────┐    ┌──────────────────┐
│              │    │                │    │                  │
│   EDA        │───▶│   Feature      │───▶│   SMOTE          │
│   8 analyses │    │   Engineering  │    │   Oversampling   │
│   14 figures │    │   Ordinal + OH │    │   61 → 210 churn │
│              │    │                │    │                  │
└──────────────┘    └────────────────┘    └────────┬─────────┘
                                                   │
                         ┌─────────────────────────┘
                         ▼
         ┌──────────────────────────────┐
         │      3 Classifiers           │
         │                              │
         │  Logistic Regression (baseline)│
         │  Random Forest (200 trees)    │
         │  XGBoost (200 trees) ⭐       │
         └──────────────┬───────────────┘
                        ▼
         ┌──────────────────────────────┐
         │    Evaluation & Explain      │
         │                              │
         │  ROC-AUC · Confusion Matrix  │
         │  SHAP Analysis · Feature Imp │
         │  Threshold Tuning            │
         │  Cost-Benefit Strategy       │
         └──────────────────────────────┘
```

---

## 📁 Notebooks

| Notebook | Size | What's Inside |
|----------|:----:|---------------|
| [`notebooks/eda_1.ipynb`](notebooks/eda_1.ipynb) | 8‑step EDA | Demographic patterns, ordering behavior, correlation analysis, churn segmentation, 14 visualizations |
| [`notebooks/model_2.ipynb`](notebooks/model_2.ipynb) | 3‑classifier training | Ordinal encoding, SMOTE, Logistic Regression / RF / XGBoost, 5‑fold CV, ROC curves |
| [`notebooks/evaluation_3.ipynb`](notebooks/evaluation_3.ipynb) | SHAP + strategy | SHAP waterfall & summary plots, feature importance comparison, threshold optimisation, business impact |

---

## 🔥 Top Predictive Features

| Feature | Gap (Retained − Churned) | Impact |
|---------|:------------------------:|:------:|
| ⏱ Time Saving | **+1.51** | Biggest satisfaction driver |
| ✅ Ease & Convenient | **+1.42** | Strongest churn correlate (r = −0.609) |
| 🏷 More Offers / Discounts | **+1.42** | Price sensitivity driver |
| 🚫 Late Delivery | **−0.86** | Churned rate it **higher** |

---

## 🧠 Model Performance

| Model | Best For |
|-------|----------|
| **Logistic Regression** | Interpretable baseline — understand which features matter most |
| **Random Forest** | Non‑linear interactions, robust to outliers |
| **XGBoost** ⭐ | **Best overall** — highest ROC‑AUC, used for SHAP explainability |

> Threshold tuning for **profit maximization** (not just F1) — a custom threshold that minimises retention cost vs. acquisition cost.

---

## 💼 Business Recommendations

1. **Fix delivery speed first** — late delivery is the #1 complaint from churned users
2. **Double down on ease & convenience** — it has the strongest negative correlation with churn
3. **Targeted offers for ₹25k–50k income segment** — highest churn rate at 39.1%
4. **Self‑employed users need attention** — 37% churn vs 11% for students
5. **Health concern messaging** — the top reason not to order (3.28/5) — highlight healthy options

---

## 📊 Visualizations

The `data/` directory contains **27+ PNG figures**:

| Category | Figures |
|----------|---------|
| **EDA** | Demographics, age vs churn, correlation matrices, feature boxplots, retained vs churned comparisons |
| **Model** | SMOTE balance, model comparison bar charts, confusion matrices, ROC curves, feature importance, cross‑validation |
| **Evaluation** | SHAP summary & waterfall, threshold optimisation curve |

---

## 🚀 Quick Start

```bash
git clone https://github.com/Mehta-27/food-delivery-churn-analysis.git
cd food-delivery-churn-analysis
pip install pandas numpy matplotlib seaborn scikit-learn xgboost imbalanced-learn shap
jupyter notebook
# Open notebooks/eda_1.ipynb
```

---

## 📁 Structure

```
food-delivery-churn-analysis/
├── data/
│   ├── onlinedeliverydata.csv     # 388 rows × 55 columns
│   ├── eda_*.png                  # 14 EDA figures
│   ├── model_*.png                # 8 modeling figures
│   └── eval_*.png                 # 2 evaluation figures
├── notebooks/
│   ├── eda_1.ipynb                # Full exploratory analysis
│   ├── model_2.ipynb              # 3‑classifier training
│   └── evaluation_3.ipynb         # SHAP + business strategy
└── EDA_Viva_Guide.md              # 22K+ viva Q&A guide
```

---

## 📖 Viva Guide

An exhaustive **22K+ character** [`EDA_Viva_Guide.md`](EDA_Viva_Guide.md) covers every question you might face in a viva / defense:

- Why SMOTE and not other resampling techniques?
- Why XGBoost over deep learning for tabular data?
- What do the SHAP summary plots tell us?
- How would you operationalise these insights?
- … and 30+ more questions

---

<p align="center">
  <sub>Built with ❤️ by <a href="https://github.com/Mehta-27">Rishit Mehta</a> · DMBI Mini‑Project</sub><br>
  <sub>Data: Survey responses from urban Indian food delivery users</sub>
</p>
