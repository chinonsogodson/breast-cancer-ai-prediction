# Advancing Breast Cancer Predictions: Integrating AI-Driven Clustering and Predictive Analytics

**MA336 – Artificial Intelligence and Machine Learning with Applications**  
**Author:** Eze Chinonso Godson  
**Student ID:** 2310186  

---

## Project Overview
This project applies unsupervised and supervised machine learning techniques to the Breast Cancer Wisconsin (Diagnostic) dataset for tumour classification (Malignant vs Benign).

### Methods Used
- **Unsupervised:** K-Means Clustering + Principal Component Analysis (PCA)
- **Supervised:** Random Forest, Support Vector Machine (SVM), Logistic Regression, K-Nearest Neighbours (KNN)

### Key Results
- Logistic Regression achieved the highest cross-validated accuracy (~98.1%)
- Random Forest, SVM and KNN also performed strongly (95–98% accuracy)
- PCA reduced dimensionality while retaining >95% of the variance

---

## Repository Structure
```
├── report/                  # Final project report (PDF)
├── code/                    # Jupyter notebook with full analysis
├── data/                    # Breast Cancer Wisconsin dataset
├── README.md
└── .gitignore
```

## Dataset
- **Source:** UCI Machine Learning Repository – Breast Cancer Wisconsin (Diagnostic)
- **Link:** https://archive.ics.uci.edu/dataset/17/breast-cancer-wisconsin-diagnostic
- **Original collector:** Dr. William H. Wolberg, University of Wisconsin Hospitals

## How to Run the Code
1. Open `code/MA336_breast_cancer.ipynb`
2. Make sure the data file is in the `data/` folder
3. Required libraries: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`

## Citation
If you use this work, please cite:

> Eze, C. G. (2024). *Advancing Breast Cancer Predictions: Integrating AI-Driven Clustering and Predictive Analytics*. MA336 Project Report, University of Essex.
