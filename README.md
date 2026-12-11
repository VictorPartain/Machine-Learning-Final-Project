# Malicious URL Detection Using Machine Learning

![Python](https://img.shields.io/badge/Python-3.14.10-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.10.0-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
[![Open In Colab](https://img.shields.io/badge/Open_In_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/drive/1z5ByMs68OwL6eiJ5f0BCi2CV20kuWsQJ?usp=sharing)

---
**Team Members:** Edmund Liu, Victor Partain, Jarion Kalel Sarmiento

## Project Overview
This repository contains the end-to-end machine learning pipeline for classifying URLs as **benign (0)** or **malicious (1)** using lexical and structural URL features. The notebook evaluates and compares three supervised classifiers:
1. **Logistic Regression** (with fold-level `StandardScaler` preprocessing)
2. **Decision Tree Classifier** (Entropy criterion, depth-tuned)
3. **Random Forest Classifier** (Ensemble bagging with randomized hyperparameter tuning)

Additionally, the notebook includes a cross-dataset feature ablation study demonstrating why protocol (`is_https`) and subdomain (`has_www`) features were removed to prevent shortcut learning.

---

## Execution Environment

- **PLATFORM:** Google Collab
- **LANGUAGE:** Python 3.14.10
- **REQUIRED LIBRARIES:**
  - `scikit-learn==1.10.0`
  - `kagglehub`
  - `pandas`
  - `numpy`
  - `matplotlib`
  - `seaborn`
  - `joblib`

> [!WARNING]
> ### Important Dependency Note (`scikit-learn==1.10.0`)
> This codebase explicitly requires ***`scikit-learn` version `1.10.0`***. because 1.9 will break since it doesn't have "alpha" has a hyperparameter for logistic regression

```diff
+ scikit-learn==1.10.0
- scikit-learn 1.9

```
### ![Step 1](https://img.shields.io/badge/Step_1-Install_Dependencies-3776AB?style=for-the-badge&logo=python&logoColor=white)

Run the installation command in **Cell 1** of the notebook:

```bash
%pip install kagglehub pandas numpy scikit-learn==1.10.0 matplotlib seaborn joblib

```

### 2. Verify Version & Restart Runtime

![Status](https://img.shields.io/badge/Target_Version-1.10.0-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Action](https://img.shields.io/badge/Colab_Action-Restart_Session-blue?style=flat-square)

After running the installation cell in Google Colab, restart the runtime if `scikit-learn` was previously loaded in the session so the upgraded binary takes effect, then run **Cell 2** to confirm the active version:

```python
import sklearn
print(sklearn.__version__)

```

### 3. Dataset & Vendored Data Setup

![Primary Data](https://img.shields.io/badge/Primary_Dataset-Auto_Downloaded-2EA44F?style=flat-square&logo=kaggle&logoColor=white)
![Ablation Data](https://img.shields.io/badge/Ablation_Dataset-Vendored_Local-F7931E?style=flat-square&logo=files&logoColor=white)

Ensure your working directory preserves the following relative structure before executing the pipeline:

```text
├── [YOUR_NOTEBOOK_NAME.ipynb]
└── data/
    └── Phishing URLs.csv

```

### 4. Run All Cells & Expected Outputs

![Execution](https://img.shields.io/badge/Execution-Run_All_Cells-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)
![Seed](https://img.shields.io/badge/Random_State-42-blue?style=flat-square)
![CV](https://img.shields.io/badge/Validation-3--Fold_StratifiedKFold-2EA44F?style=flat-square)

Once dependencies are installed (Step 1), `scikit-learn==1.10.0` is verified (Step 2), and `data/Phishing URLs.csv` is in place (Step 3), execute the full pipeline:

1. **In Google Colab:** Select **Runtime > Run all** from the top menu bar.
2. **In Local Jupyter:** Select **Cell > Run All** (or **Run > Run All Cells** in JupyterLab).

#### Final Model Performance Comparison (`N = 90,036` Holdout Test Set)

| Metric | Logistic Regression | Decision Tree | Random Forest |
| :--- | :---: | :---: | :---: |
| **Accuracy** | 0.9262 | 0.9519 | **0.9592** |
| **Precision** | 0.8793 | **0.9507** | 0.9470 |
| **Recall** | 0.7904 | 0.8361 | **0.8732** |
| **F1 Score** | 0.8324 | 0.8898 | **0.9086** |
| **ROC-AUC** | 0.9425 | 0.9690 | **0.9820** |
| **Log Loss** | 0.2315 | 0.1849 | **0.1193** |
| **CV Precision** | 0.8835 | **0.9511** | 0.9469 |
| **Tuning Time (s)** | 6.5575 | **5.9176** | 184.0308 |
| **Training Time (s)** | **0.4061** | 0.6218 | 40.5800 |
| **Prediction Time (s)** | **0.0077** | **0.0077** | 1.9899 |

> [!NOTE]
> **Key Model Trade-Off Summary**
> * **Decision Tree** (`max_depth=13`, `criterion="entropy"`) achieved the highest **Precision (`0.9507`)** and **CV Precision (`0.9511`)**, making it the strictest filter against false positives with near-instant inference (`0.0077s`).
> * **Random Forest** (`n_estimators=200`, `max_depth=30`) achieved the strongest overall generalization across **Accuracy (`0.9592`)**, **Recall (`0.8732`)**, **F1 Score (`0.9086`)**, **ROC-AUC (`0.9820`)**, and **Log Loss (`0.1193`)**, catching significantly more malicious URLs with only a `0.0037` difference in precision.

#### Generated Output Artifacts
Running all cells sequentially writes the following output files to the active working directory:

* `feature_distribution.png` — Cross-dataset `is_https` and `has_www` prevalence comparison chart (`300 DPI`)
* `feature_ablation.png` — Shortcut-learning ablation chart comparing precision and recall with and without protocol/subdomain features (`300 DPI`)
* `random_forest_search.pkl` — Serialized `RandomizedSearchCV` model artifact saved via `joblib`
* `random_forest_hyperparameter_results.csv` — Ranked cross-validation performance table across all evaluated Random Forest configurations[cite: 11, 16, 19, 27, 33]

> [!TIP]
> **Reproducibility Note**
> Every train-test split (`80/20` stratified), cross-validation fold (`3-fold StratifiedKFold`), and classifier initialization is locked to **`random_state=42`** so all metrics and confusion matrices reproduce deterministically[cite: 14, 15, 21, 26].
