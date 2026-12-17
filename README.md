# Diabetes Prediction System – Machine Learning with Scikit-learn and DVC

**Submitted By:** Amna Sheikh  
**Registration Number:** [Your Registration Number]  
**Course:** MLOps  
**Instructor:** Tehreem Qasim  
**Department:** Institute of Information Technology  
**University:** Quaid-i-Azam University, Islamabad

---

## Repository Contents

- [**screenshots/**](https://github.com/amenahshekh/Diabetes-Classification/tree/main/screenshots) – Practical evidence of model evaluation and DVC tracking.
- [**src/**](https://github.com/amenahshekh/Diabetes-Classification/tree/main/src) – Python implementation files for preprocessing and model training.
- [**data/**](https://github.com/amenahshekh/Diabetes-Classification/tree/main/data) – Processed training and testing datasets.
- [**models/**](https://github.com/amenahshekh/Diabetes-Classification/tree/main/models) – Trained machine learning models.
- [**results/**](https://github.com/amenahshekh/Diabetes-Classification/tree/main/results) – Model evaluation results.
- [**model_comparison.csv**](https://github.com/amenahshekh/Diabetes-Classification/blob/main/results/model_comparison.csv) – Performance comparison of all three classifiers.
- [**final_model_comparison.txt**](https://github.com/amenahshekh/Diabetes-Classification/blob/main/final_model_comparison.txt) – Detailed evaluation metrics and comparative analysis.

---

## Introduction

This project implements a diabetes prediction solution using supervised machine learning techniques. It explores multiple classification algorithms and compares their performance to identify an effective predictive model. Git and DVC are incorporated to maintain source code history and manage machine learning assets.

---

## Implementation Process

The project was completed through the following stages:

1. Explored a dataset consisting of 5,000 observations and 15 input attributes, with no missing entries.
2. Divided the data into training and testing subsets using stratified sampling (80:20).
3. Normalized numerical features through Min-Max Scaling.
4. Addressed class imbalance in the training subset using the SMOTE oversampling technique.
5. Developed three classification models: KNN, Decision Tree and Random Forest.
6. Evaluated model performance using accuracy, precision, recall and confusion matrices.
7. Exported trained machine learning models using Joblib.
8. Integrated DVC to track datasets, trained models and generated results.
9. Used Git and GitHub for source code version control.

---

## Classification Performance

Three machine learning classifiers were trained and evaluated to compare their predictive performance.

### Model Comparison

The following image presents the comparative evaluation of KNN, Decision Tree and Random Forest.

[View Model Comparison Screenshot](https://github.com/amenahshekh/Diabetes-Classification/blob/main/screenshots/model%20comp.png)

### Detailed Model Results

The complete evaluation results are available in CSV format:

[**View Model Comparison Results (CSV)**](https://github.com/amenahshekh/Diabetes-Classification/blob/main/results/model_comparison.csv)

Based on the experimental results, Decision Tree and Random Forest achieved perfect scores across the evaluated metrics, whereas KNN produced slightly lower results.

---

## DVC Tracking Evidence

DVC was integrated to maintain versions of the original dataset, processed datasets, trained models and evaluation results.

### 1. DVC Status

The following screenshot demonstrates the DVC status of the tracked project files.

[View DVC Status Screenshot](https://github.com/amenahshekh/Diabetes-Classification/blob/main/screenshots/dvc%20status.png)

### 2. DVC Tracked Files

This screenshot provides evidence of the files tracked through DVC, including datasets and trained models.

[View DVC Tracked Files Screenshot](https://github.com/amenahshekh/Diabetes-Classification/blob/main/screenshots/dvc%20tracked%20files.png)

---

## Development Tools and Libraries

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas |
| Machine Learning | Scikit-learn |
| Class Balancing | Imbalanced-learn |
| Model Serialization | Joblib |
| Version Control | Git and GitHub |
| Data Versioning | DVC |

---

## Execution Instructions

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Prepare and Preprocess the Dataset

```bash
python src/preprocessing.py
```

### 3. Train and Evaluate Models

```bash
python src/train_models.py
```

### 4. Verify DVC Tracking

```bash
python -m dvc status
```

---

## Project Repository

The complete implementation, supporting files and practical evidence are available on GitHub.

[**Diabetes Prediction System – Amna Sheikh**](https://github.com/amenahshekh/Diabetes-Classification)