# Breast Cancer Classification Project

## Overview
This project implements a **Logistic Regression classifier** to predict whether a breast tumor is malignant or benign using the sklearn breast cancer dataset.

## Dataset
The project uses the **Breast Cancer Wisconsin (Diagnostic) Dataset** from scikit-learn:
- **Samples**: 569 patients
- **Features**: 30 numeric features (tumor characteristics)
- **Target**: Binary classification (0 = Malignant, 1 = Benign)

### Features
- Radius, Texture, Perimeter, Area
- Smoothness, Compactness, Concavity
- Concave points, Symmetry, Fractal dimension
- (And their mean, standard error, and worst values)

## Model
**Logistic Regression** - A linear classification algorithm that:
- Estimates probability of tumor being malignant/benign
- Uses scaled features for better performance
- Fast training and interpretable results

## Getting Started

### Installation
```bash
pip install -r requirements.txt
```

### Running the Notebook
```bash
jupyter notebook breast_cancer_classification_logistic_regression.ipynb
```

## Workflow
1. **Load Dataset** - Use sklearn's breast cancer dataset
2. **Data Exploration** - Check shape, missing values, statistics
3. **Feature Preparation** - Create DataFrame with features and target
4. **Train-Test Split** - 67/33 split with random_state=101
5. **Feature Scaling** - Standardize features using StandardScaler
6. **Model Training** - Train Logistic Regression classifier
7. **Evaluation** - Calculate accuracy on training and test sets

## Results
The model achieves high accuracy on both training and test sets, demonstrating good generalization on the breast cancer classification task.

## Files
- `breast_cancer_classification_logistic_regression.ipynb` - Main notebook
- `README.md` - This file
- `requirements.txt` - Dependencies
- `.gitignore` - Git configuration

## Author
Ankit

<<<<<<< HEAD
## License
MIT License
=======
>>>>>>> eeb9ac52366944e9307bf70911b3bf190c787e1e
