# Telecom Customer Churn Prediction

## Project Overview
This project analyzes customer churn in the telecommunications industry using the Cell2Cell Telecom Customer Churn dataset. It follows a data science workflow that includes data understanding, data cleaning, exploratory data analysis (EDA), statistical hypothesis testing, preprocessing, classification, and model evaluation.

The objective is to investigate customer characteristics associated with churn and build baseline machine learning models to classify customers as churn or non-churn.

## Problem Statement
Customer churn occurs when customers discontinue a service. Identifying customers who may be at risk of leaving can help a telecommunications business investigate customer needs and plan retention activities.

This project treats churn prediction as a supervised binary classification problem:
- `No` = 0 (customer did not churn)
- `Yes` = 1 (customer churned)

## Dataset
- **Dataset:** Cell2Cell Telecom Customer Churn
- **Source:** [Kaggle – Telecom Churn (Cell2Cell)](https://www.kaggle.com/datasets/jpacse/datasets-for-churn-telecom)
- **File used:** `cell2celltrain.csv`
- **Records:** 51,047
- **Columns:** 58
- **Target column:** `Churn`

### Dataset acquisition
1. Open the Kaggle dataset link above.
2. Download the dataset files.
3. Extract the downloaded archive.
4. Place `cell2celltrain.csv` in the same working directory as the Jupyter Notebook.
5. Open and run `Telecom_Churn_Project.ipynb`.

The dataset CSV is not included in this repository. Please obtain it directly from the Kaggle source.

## Project Objectives
- Inspect the dataset structure, data types, missing values, duplicates, and unusual observations.
- Explore churn distribution and customer attributes through descriptive statistics and visualizations.
- Conduct statistical hypothesis tests to compare selected attributes across churn groups.
- Prepare numerical and categorical features for machine learning.
- Train Logistic Regression and K-Nearest Neighbors (KNN) classifiers.
- Evaluate model performance using accuracy, precision, recall, F1-score, ROC-AUC, and confusion matrices.
- Present evidence-based recommendations and discuss project limitations.

## Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn

## Methodology
1. Data loading and initial inspection
2. Data quality assessment and exploratory data analysis
3. Missing-value handling and feature preparation
4. Stratified 80:20 train-test split
5. Numerical scaling and categorical one-hot encoding
6. Logistic Regression model training
7. KNN model training and validation-based selection of K
8. Held-out test evaluation and interpretation

Preprocessing transformations were fitted on training data and then applied to test data. Retention-related attributes were excluded from the primary model because their timing relative to the churn outcome could not be verified.

## Model Results

| Metric | Logistic Regression | KNN (K=3) |
|---|---:|---:|
| Accuracy | 70.92% | 64.92% |
| Precision | 45.23% | 33.69% |
| Recall | 4.35% | 22.47% |
| F1-score | 7.94% | 26.96% |
| ROC-AUC | 0.6041 | 0.5369 |

KNN (K=3) achieved higher recall and F1-score for the churn class, while Logistic Regression achieved higher accuracy, precision, and ROC-AUC. Both models have limitations and should be considered baseline models rather than deployment-ready systems.

## Repository Contents
- `Telecom_Churn_Project.ipynb` – Jupyter Notebook containing the analysis, code, visualizations, statistical tests, and model evaluation.
- `README.md` – Project overview and reproduction instructions.
- `requirements.txt` – Python dependencies.
- `Report.pdf` – Final project report (if included).

## Installation
Install the required libraries using:

```bash
pip install -r requirements.txt
```

## How to Run
1. Clone or download this repository.
2. Download `cell2celltrain.csv` from the Kaggle source and place it in the notebook directory.
3. Install the dependencies.
4. Open `Telecom_Churn_Project.ipynb` in Jupyter Notebook.
5. Run the notebook cells in order.

## Limitations
- The target classes are imbalanced.
- Both baseline models have limited churn recall.
- Some features contain missing or unknown values.
- Potentially timing-sensitive retention attributes were excluded conservatively.
- The analysis is observational and does not establish causal relationships.
- Model performance should be validated on independent or newer data before operational use.

## Author
**Syeda Bisma Iqbal**  
BS Computer Science – Semester 06  

## Contributer
**Mahnoor Zahra**
BS Computer Science – Semester 06  

Course: Introduction to Data Science (CSC-487), Fall 2026
