# NM-CNFP: Novel Multimodal Clinical Narrative Fusion Paradigm

## 📊 Project Overview
A comprehensive heart disease prediction framework combining structured clinical data, fuzzy logic for interpretability, and NLP on medical narratives. Achieves 0.97 AUC via robust ensemble fusion, with ablation studies, fairness analysis, and 20+ clinical fuzzy rules providing actionable insights for cardiac risk assessment.

## 🎯 300-Character Summary
A multimodal cardiac risk prediction system integrating structured clinical features, fuzzy logic for interpretability, and NLP on medical narratives. Achieves 0.97 AUC via ensemble fusion, with ablation studies, fairness analysis, and 20+ clinical rules for comprehensive heart disease assessment.

## 📁 Repository Structure
NM-CNFP/
├── data/ # Datasets
│ ├── enhanced_heart_data.csv # Main clinical dataset
│ └── medical_case_reports.txt # Narrative case reports
├── notebooks/
│ └── NM_CNFP.ipynb # Main analysis notebook
├── results/ # Generated outputs
├── .gitattributes
├── LICENSE
└── README.md

text

## 📊 Dataset Description

### `enhanced_heart_data.csv`
- **Records**: 720 patient cases (balanced: 360 healthy, 360 with heart disease)
- **Features**: 17 columns including:
  - **Structured clinical data** (13 features): age, sex, cp (chest pain), trestbps, chol, etc.
  - **Target**: `num` (0=no heart disease, 1=heart disease present)
  - **Narrative**: Clinical text description for each case
  - **Derived categories**: bp_category, chol_category

### `medical_case_reports.txt`
- Contains 3 sample medical narratives from the dataset
- Used for NLP model development and validation
- Shows the structure and content of clinical narratives

## 🚀 Key Features

### 1. **Multimodal Fusion Architecture**
- **Structured data**: 13 clinical parameters
- **Fuzzy features**: 12 interpretable membership functions
- **Text embeddings**: 50-dimensional TF-IDF/SBERT embeddings
- **Ensemble fusion**: Weighted combination of RF, XGBoost, Logistic Regression

### 2. **Comprehensive Analysis**
- **Ablation studies**: 7 feature combinations tested
- **Fairness analysis**: Age/sex subgroup performance evaluation
- **Error analysis**: Detailed clinical interpretation of misclassifications
- **Fuzzy rules**: 20+ clinically interpretable rules for risk assessment

### 3. **Visualizations**
- ROC curves comparison
- Feature importance analysis
- Ablation study results
- Subgroup performance analysis
- Calibration curves
- Confusion matrices

## 📈 Performance Highlights
- **Best Fusion AUC**: 0.970
- **Best NLP Model**: TF-IDF + RF (AUC: 1.000)
- **Fairness Consistency**: AUC ranges 0.841-0.960 across subgroups
- **Ablation Findings**: ML+NLP combination performs best (AUC: 0.924)

## 🛠️ Installation & Usage

### Requirements
```bash
pip install scikit-fuzzy numpy pandas scikit-learn xgboost lightgbm matplotlib seaborn