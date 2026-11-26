# breast-cancer-diagnosis-prediction

# Breast Cancer Diagnosis Prediction with Feature Selection

## 1. Project Overview

Breast cancer is one of the most common types of cancer worldwide. Early and accurate identification of breast tumors is important for supporting effective medical decision-making.

This project aims to develop a machine learning-based predictive system that classifies breast tumors as either **Benign or Malignant** using diagnostic measurements.

The project focuses on predictive analytics, exploratory data analysis, feature selection, and supervised machine learning classification techniques. Multiple machine learning algorithms will be implemented and compared to identify the most suitable model for breast cancer diagnosis prediction.

## 2. Problem Statement

The objective of this project is to develop a binary classification model capable of predicting whether a breast tumor is benign or malignant based on its diagnostic characteristics.

The model will use numerical measurements extracted from breast tumor samples to identify patterns that distinguish benign tumors from malignant tumors.

An additional focus is to investigate whether feature selection can improve model performance by identifying the most relevant diagnostic measurements.

## 3. Project Objectives

The main objectives are:

- Classify breast tumors into benign and malignant categories.
- Perform exploratory data analysis (EDA) to understand the dataset.
- Identify and handle missing values, duplicate records, and data inconsistencies.
- Analyze relationships between diagnostic features.
- Apply feature selection techniques to identify the most important predictors.
- Develop multiple supervised machine learning classification models.
- Compare model performance with and without feature selection.
- Evaluate models using appropriate classification metrics.
- Identify the best-performing model based on evaluation results.

## 4. Dataset Description

The project uses the Breast Cancer Wisconsin (Diagnostic) dataset.

The dataset contains diagnostic measurements of breast tumors and a corresponding diagnosis label.

### Dataset Information

- **Total observations:** 569
- **Total columns:** 32
- **Target variable:** diagnosis
- **Predictor features:** 30 numerical diagnostic measurements
- **Identification column:** id

### Target Variable

The diagnosis column contains two classes:

| Diagnosis | Meaning | Encoded Value |
|---|---|---|
| B | Benign | 0 |
| M | Malignant | 1 |

### Diagnostic Features

The dataset contains 30 numerical features organized into three groups:

1. Mean measurements
2. Standard error measurements
3. Worst measurements

Examples include:

- Radius
- Texture
- Perimeter
- Area
- Smoothness
- Compactness
- Concavity
- Concave Points
- Symmetry
- Fractal Dimension

The `id` column will be excluded from model training because it is an identification variable rather than a diagnostic measurement.

## 5. Project Methodology

The project follows a structured machine learning workflow:

1. Dataset collection and loading
2. Data understanding and inspection
3. Data cleaning and preprocessing
4. Exploratory Data Analysis (EDA)
5. Feature selection
6. Train-test splitting
7. Feature scaling where required
8. Machine learning model development
9. Model evaluation and comparison
10. Final model selection and prediction

## 6. Exploratory Data Analysis (EDA)

Exploratory Data Analysis will be performed to understand the characteristics and distribution of the dataset.

The analysis includes:

- Dataset dimensions and data types
- Missing value analysis
- Duplicate record detection
- Statistical summaries
- Benign and malignant class distribution
- Feature distribution analysis
- Correlation analysis
- Outlier identification using boxplots
- Comparison of diagnostic measurements across tumor classes

Visualizations will be created using Matplotlib and Seaborn.

## 7. Feature Selection Techniques

Feature selection is an important component of this project.

The purpose is to identify the most relevant diagnostic features while reducing unnecessary or redundant information.

The following techniques will be investigated:

- **Correlation-based Feature Selection:** Identifies highly correlated features.
- **Mutual Information:** Measures the relationship between individual features and the target variable.
- **Recursive Feature Elimination (RFE):** Selects important features by recursively eliminating less relevant ones.

The selected features will be used to train machine learning models and compare their performance against models trained using all available features.

Feature selection will be performed using training data only to prevent data leakage.

## 8. Machine Learning Algorithms

The project will investigate the following supervised machine learning algorithms:

| Algorithm | Purpose |
|---|---|
| Logistic Regression | Baseline binary classification |
| Decision Tree | Classification using decision rules |
| Random Forest | Ensemble-based classification |
| Support Vector Machine (SVM) | Classification using optimal decision boundaries |
| K-Nearest Neighbors (KNN) | Classification based on neighboring observations |

Each algorithm will be evaluated using both the complete feature set and selected features.

## 9. Model Evaluation Metrics

The models will be evaluated using the following metrics:

- **Accuracy:** Measures the overall proportion of correct predictions.
- **Precision:** Measures how many predicted malignant cases are actually malignant.
- **Recall (Sensitivity):** Measures how many actual malignant cases are correctly identified.
- **Specificity:** Measures how many actual benign cases are correctly identified.
- **F1-Score:** Represents the balance between precision and recall.
- **Confusion Matrix:** Shows correct and incorrect classifications.
- **ROC-AUC:** Measures the model's ability to distinguish between benign and malignant tumors.

Special attention will be given to malignant tumor recall because incorrectly classifying a malignant tumor as benign is a particularly important error.

## 10. Technologies and Libraries

The project will be developed using Python and the following libraries:

| Technology / Library | Application |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and feature selection |
| Jupyter Notebook | Interactive development |
| Git | Version control |
| GitHub | Project collaboration and code hosting |
| VS Code | Development environment |

## 11. Project Folder Structure

The repository is organized as follows:

```text
breast-cancer-diagnosis-prediction/
│
├── data/
│   ├── breast_cancer_40_features.csv
│   └── breast_cancer_cleaned.csv
│
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_feature_selection.ipynb
│   ├── 03_model_training.ipynb
│   └── 04_model_evaluation.ipynb
│
├── reports/
│
├── results/
│   └── figures/
│
├── src/
│
├── main.py
│
├── README.md
│
└── requirements.txt
```

## 12. Installation and Setup

Follow these steps to run the project locally.

### Step 1: Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the project directory

```bash
cd breast-cancer-diagnosis-prediction
```

### Step 3: Install the required dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Open the project in VS Code

```bash
code .
```

### Step 5: Run the Jupyter notebooks

Open the notebooks inside the `notebooks` directory and execute the cells sequentially.

## 13. Team Members

This project is developed collaboratively by a team of two members.

| Team Member | Responsibilities |
|---|---|
| Person 1 | Dataset collection, data preprocessing, exploratory data analysis, and visualization |
| Person 2 | Feature selection, machine learning model development, model evaluation, and comparison |

Both members will collaborate on the final documentation, results interpretation, and project presentation.

## 14. Expected Outcomes

The expected outcomes of this project include:

- A machine learning system capable of classifying breast tumors as benign or malignant.
- Identification of important diagnostic features.
- Comparison of different feature selection techniques.
- Performance comparison of multiple machine learning algorithms.
- Evaluation of the impact of feature selection on classification performance.
- Identification of a suitable final classification model.

Actual performance results and conclusions will be added after completing the experiments.

## 15. Future Scope

Potential future improvements include:

- Hyperparameter optimization to improve model performance.
- Investigation of additional feature selection methods.
- Implementation of explainable AI techniques to interpret predictions.
- Development of a simple web application for interactive predictions.
- Further validation using independent datasets.

## 16. Disclaimer

This project is developed for academic and educational purposes. The predictions generated by the machine learning models are not intended to replace professional medical advice, clinical examination, or diagnosis.