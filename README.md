# Diabetes Risk Predictor Pipeline

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nandhini1695/2303A51695/blob/main/diabetes_prediction_pipeline.ipynb)

## Project Overview
This repository contains an end-to-end Machine Learning pipeline developed in Google Colab to predict patient diabetes risk using a Random Forest Classifier. 

### Key Features Implemented:
* **Data Engineering:** Cleaned clinical missing data profiles using feature-median imputation.
* **Standardization:** Normalized skewed data ranges using Scikit-Learn's `StandardScaler`.
* **Hyperparameter Tuning:** Optimized classification metrics using cross-validated `GridSearchCV`.
* **Model Persistence:** Exported trained architecture pipelines into decoupled `.pkl` production weights via `joblib`.
