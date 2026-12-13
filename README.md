# Hybrid Ensemble Learning for PCOS Prediction (LightGBM + CatBoost)

Group project for CSCI 4340 Machine Learning (Kulliyyah of ICT, IIUM, Semester 1 2025/26). Predicts Polycystic Ovary Syndrome (PCOS) from clinical, hormonal and physical features by blending two gradient boosting models.

## Approach
- **Data:** the public Kaggle *Polycystic Ovary Syndrome (PCOS)* dataset (`PCOS_data_without_infertility.xlsx`). The data file is not included; download it and place it next to the notebook.
- **Preprocessing:** column cleaning, unit conversion, missing-value imputation, exploratory analysis and correlation heatmaps.
- **Models:** LightGBM, CatBoost (Bayesian hyperparameter optimisation), plus a neural network and other baselines for comparison.
- **Hybrid:** the predicted probabilities of LightGBM and CatBoost are blended with a weight (alpha) optimised on validation data (about 50/50 in the final run).
- **Extras:** evaluation visualisations and a prediction function for a new patient with each model's contribution broken down.

## Results (held-out test set, 109 patients)
| Metric | LightGBM | CatBoost | Hybrid |
|---|---|---|---|
| Accuracy | **92.66** | 90.83 | 91.74 |
| Precision | **93.75** | 90.62 | 93.55 |
| Recall | **83.33** | 80.56 | 80.56 |
| F1 | **88.24** | 85.29 | 86.57 |
| Log loss (lower is better) | 0.30 | 0.28 | **0.25** |
| ROC-AUC | 95.51 | 96.04 | **96.35** |
| PR-AUC | 94.03 | 94.36 | **94.86** |

The hybrid gives the best probability quality (log loss, ROC-AUC, PR-AUC), while LightGBM alone is slightly ahead on accuracy and F1 on this small test set.

## Run it
Open `pcos_hybrid_lightgbm_catboost.ipynb` in Google Colab, upload the dataset file, and run the cells in order.

## Team
Adni Nisrina Binti Zailanee, 'Aisyah Syazana Binti Mohd Tahir, Umairah Izzati Binti Badly Shah, Nurrin Nasyuha Binti Mohd Zaniel.

*Educational project, not a medical diagnostic tool.*
