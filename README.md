# Malicious URL Detection Using Machine Learning

**Team Members:** Edmund Liu, Victor Partain, Jarion Kalel Sarmiento

## Project Overview
This repository contains the end-to-end machine learning pipeline for classifying URLs as **benign (0)** or **malicious (1)** using lexical and structural URL features. The notebook evaluates and compares three supervised classifiers:
1. **Logistic Regression** (with fold-level `StandardScaler` preprocessing)
2. **Decision Tree Classifier** (Entropy criterion, depth-tuned)
3. **Random Forest Classifier** (Ensemble bagging with randomized hyperparameter tuning)

Additionally, the notebook includes a cross-dataset feature ablation study demonstrating why protocol (`is_https`) and subdomain (`has_www`) features were removed to prevent shortcut learning.


## Execution Environment 

* **PLATFORM:** Google Collab
* **LANGUAGE:** Python 3.14.10
* **REQUIRED LIBRARIES:**
  *`scikit-learn==1.10.0`
  *`kagglehub`
  *`pandas`
  *`numpy`
  *`matplotlib`
  *`seaborn`
  *`joblib`

### Important Dependency Note (`scikit-learn==1.10.0`)
This codebase explicitly requires ***`scikit-learn` version `1.10.0`***. because 1.9 will break since it doesn't have "alpha" has a hyperparameter for logistic regression

