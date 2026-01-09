# Multi-Omics Deep Learning for Cancer Recurrence Prediction

This repository contains a research-grade deep learning framework for predicting cancer recurrence using multi-omics data. The approach integrates multiple molecular layers (e.g. mRNA, miRNA, SNV) and biological pathway knowledge to produce accurate and interpretable predictions for precision oncology applications.

This work was developed as part of an academic research internship with the Yong Loo Lin School of Medicine, National University of Singapore (NUS), focusing on improving both **performance** and **interpretability** in multi-omics modeling.
  
---

## 🔬 Problem Motivation

Cancer progression involves complex interactions across genomic, transcriptomic, and epigenomic layers. Single-omics approaches often fail to capture these interactions, leading to limited clinical utility.

Key challenges in multi-omics ML include:
- High feature dimensionality vs small sample sizes
- Missing omics layers across patients
- Poor interpretability of deep models
- Limited biological grounding in model architectures :contentReference[oaicite:0]{index=0}

This project addresses these challenges through biologically meaningful modeling and interpretable fusion strategies.

---

## 🧠 Proposed Architecture Overview

The framework consists of **two training phases**:

### **Phase 1 — Omics-Specific Learning**
1. Construct a **(samples × pathways × genes)** 3D tensor leveraging KEGG pathway membership  
2. Apply **self-attention across pathways** to learn pathway interactions  
3. Train **independent view classifiers** for each omics modality

Motivation:
- Pathways act as biologically grounded "tokens"
- Attention reveals pathway–pathway relationships
- No inter-sample message passing → better interpretability 

### **Phase 2 — Multi-View Fusion with VCDN**
Outputs from Phase 1 classifiers are fused using:
- **VCDN (View Correlation Discovery Network)** to model cross-view correlations
- Final neural classifier for recurrence prediction 

This fusion method is superior to naive concatenation or averaging.

---

## 🧬 Biological Interpretability

This framework improves interpretability through:

✔ Pathway-level modeling  
✔ Extractable attention weights  
✔ No sample-sample graph dependencies (unlike GCN-based approaches)  
✔ SHAP extensions planned for gene-level attribution 

Benefits for clinical/biological use:
- Identifies important pathways
- Supports biomarker discovery
- Enhances model trustworthiness

---

## 📊 Datasets & Application

Evaluated on **cancer recurrence prediction** across four datasets:

| Cancer Type | Omics Views Used |
|---|---|
| AML | mRNA, miRNA |
| BLCA | mRNA, miRNA, SNV |
| BRCA | mRNA, miRNA, SNV |
| WT | mRNA, miRNA |

Source data include:
- TCGA (adult cancers)
- TARGET (paediatric cancers)
- KEGG pathways for biological context 

---

## 🧪 Validation Strategy

**Repeated Stratified K-Fold Cross Validation**
- Repeats: 10
- Folds: 5
- Total runs: 50
- Metrics: Accuracy, F1, Precision, Recall, AUC, AUPR 

This yields reliable estimates under small-sample constraints.

---

## 📈 Results Summary

Compared against **DeepKEGG (2024)** baseline:

- Outperformed DeepKEGG in multiple datasets
- Comparable variance and generalizability across all folds 

The model shows strong potential with further tuning.

---
