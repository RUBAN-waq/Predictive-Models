# Predictive-Models
# Breast Cancer Prediction Using Machine Learning

A machine learning project that predicts whether a breast tumor is **malignant** or **benign** using a **Random Forest Classifier** trained on the Breast Cancer Wisconsin (Diagnostic) dataset.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Project Workflow](#project-workflow)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [Project Structure](#project-structure)
- [Future Improvements](#future-improvements)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## Overview

Early and accurate detection of breast cancer is critical for effective treatment. This project builds a predictive model that classifies tumors as malignant or benign based on 30 numerical features computed from digitized images of fine needle aspirates (FNA) of breast masses.

The model is evaluated using accuracy, a classification report, a confusion matrix, and the ROC curve with AUC score.

---

## Dataset

The project uses the **Breast Cancer Wisconsin (Diagnostic) Dataset**, available directly through `sklearn.datasets.load_breast_cancer()`.

| Property | Value |
|----------|-------|
| Samples | 569 |
| Features | 30 numeric features |
| Classes | Malignant (0), Benign (1) |
| Missing Values | None |

Features describe characteristics of cell nuclei such as radius, texture, perimeter, area, smoothness, compactness, concavity, symmetry, and fractal dimension (mean, standard error, and worst values).

---

## Project Workflow

1. **Load Dataset**: Import the dataset from scikit-learn into a Pandas DataFrame
2. **Train/Test Split**: 80% training, 20% testing, with stratified sampling and `random_state=42`
3. **Model Creation**: Random Forest Classifier with 100 trees
4. **Training**: Fit the model on the training data
5. **Prediction**: Generate class predictions and probabilities
6. **Evaluation**: Accuracy, classification report, confusion matrix, ROC curve and AUC
7. **Visualization**: Save the confusion matrix and ROC curve as images

---

## Tech Stack

- **Language:** Python 3
- **Data Handling:** Pandas, NumPy
- **Machine Learning:** scikit-learn
- **Visualization:** Matplotlib, Seaborn

---

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/breast-cancer-prediction.git
   cd breast-cancer-prediction
   ```

2. **(Optional) Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate      # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

   Or install manually:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```

---

## Usage

Run the script:

```bash
python main.py
```

The script will:

- Load and display the dataset summary
- Train the Random Forest model
- Print accuracy and the classification report
- Save `confusion_matrix.png` and `roc_curve.png` in the project folder

---

## Results

| Metric | Value |
|--------|-------|
| Algorithm | Random Forest Classifier |
| Accuracy | ~96% |
| ROC AUC | ~0.99 |

> Exact values may vary slightly depending on your scikit-learn version.

### Confusion Matrix

![Confusion Matrix](c<img width="643" height="490" alt="image" src="https://github.com/user-attachments/assets/43b2e5f6-87e5-4a7b-8437-97c00ee9b1cb" />
)

### ROC Curve

![ROC Curve](<img width="690" height="490" alt="image" src="https://github.com/user-attachments/assets/1d7a281f-156b-46a6-a157-dcf40460800e" />

)

---

## Project Structure

```
breast-cancer-prediction/
│
├── main.py                 # Main script
├── requirements.txt        # Project dependencies
├── confusion_matrix.png    # Generated confusion matrix
├── roc_curve.png           # Generated ROC curve
└── README.md               # Project documentation
```

---

## Future Improvements

- Hyperparameter tuning with GridSearchCV or RandomizedSearchCV
- Cross-validation for more robust evaluation
- Feature importance analysis
- Comparison with other models (SVM, Logistic Regression, XGBoost)
- Deployment as a web app using Streamlit or Flask

---

## Disclaimer

This project is for **educational purposes only**. It is not a medical diagnostic tool and should not be used to make clinical decisions.


