
# 🧪 AI-Powered Drug Discovery for EGFR Inhibitors

This project uses machine learning and bioinformatics to predict potential drug candidates targeting EGFR (Epidermal Growth Factor Receptor).

---

## 🚀 Project Overview

Drug discovery is traditionally slow and expensive.  
This project demonstrates how AI can accelerate early-stage drug screening using real biological data.

---

## 🎯 Objectives

- Collect real bioactivity data from ChEMBL
- Clean and preprocess chemical datasets
- Convert molecular structures into ML features
- Build predictive models for drug activity
- Perform virtual screening of compounds

---

## 🧬 Target Protein

EGFR (Epidermal Growth Factor Receptor)

A key protein involved in cancer progression and a major drug target in oncology.

---

## 📊 Dataset

- Source: ChEMBL database
- Features:
  - SMILES structures
  - IC50 values
- Processed into pIC50 for modeling

---

## 🧹 Data Processing

- Removed missing values
- Standardized IC50 units
- Converted to pIC50 scale
- Filtered biologically relevant compounds

---

## 🧬 Feature Engineering

Molecular structures were converted into numerical representations using:

- RDKit Morgan Fingerprints (2048-bit)

---

## 🤖 Machine Learning Models

### Regression Model
- Predicts compound potency (pIC50)
- R² Score: ~0.67
- RMSE: ~0.88

### Classification Model
- Predicts active vs inactive compounds
- Accuracy: 87%
- ROC-AUC: 0.91

---

## 💊 Virtual Screening

The trained model is used to:

- Predict unseen compounds
- Rank potential drug candidates
- Identify strong EGFR inhibitors

---

## 🧠 Tech Stack

- Python
- Pandas, NumPy
- RDKit
- Scikit-learn
- ChEMBL Web API

---

## 📌 Key Insight

Machine learning can effectively learn structure–activity relationships and help accelerate early-stage drug discovery.

---

## 🚀 Future Work

- Add deep learning models
- Molecular docking integration
- ADMET prediction
- Larger chemical libraries screening

---

## 👨‍🔬 Outcome

A complete end-to-end AI drug discovery pipeline built using real bioinformatics data.
