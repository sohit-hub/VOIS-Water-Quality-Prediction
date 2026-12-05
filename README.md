# Water Quality Prediction and Analysis

**VOIS - AICTE AI & Machine Learning Internship (Batch 2, 2026-2027)**  
**Student:** Sohit Kushwaha  
**AICTE Student ID:** `STU2ccf21f893b501791957751`

## Project Overview
This project analyzes `water_potability.csv` (3,276 water samples across 9 physicochemical measurements) to predict whether water is potable (`1`) or non-potable (`0`). Missing values in `Sulfate` (23.8%), `ph` (15.0%), and `Trihalomethanes` (4.9%) are handled using leakage-free `SimpleImputer(strategy='median')` inside `scikit-learn` `Pipeline` objects after a stratified 80/20 train-test split.

## Model Comparison (Test Set, N = 656)
| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Logistic Regression | 0.4893 | 0.3842 | 0.5117 | 0.4389 | 0.4891 |
| Decision Tree | 0.6052 | 0.4941 | 0.4922 | 0.4932 | 0.6058 |
| Random Forest | 0.6570 | 0.5829 | 0.4258 | 0.4921 | 0.6511 |

- **Top Predictive Features (Random Forest):** `ph` (0.1552), `Sulfate` (0.1324), and `Chloramines` (0.1248).
- **Important Limitation:** The dataset lacks microbiological tests (e.g., *E. coli*) and heavy-metal measurements (arsenic, lead). Model predictions are intended only for early screening and cannot replace certified laboratory water testing.

## Repository Files
- `Water_Quality_Prediction_Sohit_Kushwaha.ipynb` - Complete EDA, visualizations, pipeline training, evaluation, and sample prediction.
- `water_potability.csv` - Source dataset (3,276 rows, 10 columns).
- `water_potability_rf_model.pkl` - Saved Random Forest classification pipeline.

## How to Run
```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook Water_Quality_Prediction_Sohit_Kushwaha.ipynb
'''
