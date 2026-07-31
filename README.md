# Vertebral Column Classification Using K-Nearest Neighbors

## Overview

This project applies the K-Nearest Neighbors (KNN) classification algorithm to the Vertebral Column dataset to distinguish between normal and abnormal spinal conditions. The workflow includes data preprocessing, exploratory data analysis, model training, hyperparameter tuning, evaluation, and comparison of multiple distance metrics.

---

## Dataset

**Dataset:** Vertebral Column Data Set

The dataset contains biomechanical measurements of the spine and a binary target variable indicating whether the patient has a normal or abnormal spinal condition.

Features include:

- Pelvic Incidence
- Pelvic Tilt
- Lumbar Lordosis Angle
- Sacral Slope
- Pelvic Radius
- Degree of Spondylolisthesis

Target:

- Normal (0)
- Abnormal (1)

---

## Objectives

- Perform exploratory data analysis.
- Visualize feature distributions.
- Train a KNN classifier.
- Identify the optimal number of neighbors (k).
- Evaluate model performance.
- Compare different distance metrics.
- Analyze learning behavior using learning curves.

---

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Project Workflow

### 1. Data Preprocessing

- Load the Vertebral Column dataset
- Rename feature columns
- Convert class labels into binary values
- Split data into training and testing sets

---

### 2. Exploratory Data Analysis

The project includes:

- Scatter plots
- Box plots
- Feature visualization
- Distribution analysis

---

### 3. K-Nearest Neighbors Classification

Implemented KNN classification using:

- Euclidean Distance
- Manhattan Distance
- Minkowski Distance
- Chebyshev Distance
- Mahalanobis Distance

---

### 4. Model Evaluation

Performance was evaluated using:

- Accuracy
- Confusion Matrix
- Precision
- F1 Score
- True Positive Rate (TPR)
- True Negative Rate (TNR)

---

### 5. Hyperparameter Tuning

The model searches for the optimal value of **k** by:

- Computing train and test error
- Plotting error versus k
- Selecting the value with the lowest test error

---

### 6. Learning Curve

A learning curve was generated to evaluate how classification performance changes as the training set size increases.

---

## Repository Structure

```
.
├── Vertebral_Column_Classification.ipynb
├── README.md
└── data/
    └── vertebral_column_data/
        └── column_2C.dat
```

## Key Concepts Demonstrated

- Supervised Machine Learning
- Classification
- K-Nearest Neighbors (KNN)
- Distance Metrics
- Data Visualization
- Hyperparameter Optimization
- Model Evaluation
- Exploratory Data Analysis (EDA)

---

## Results

The notebook compares several distance metrics and identifies the combination of metric and neighborhood size that minimizes classification error.

Performance is assessed using multiple evaluation metrics to provide a comprehensive comparison between models.

---

## Academic Context

This project was completed as part of a course assignment for **DSCI 552 – Machine Learning for Data Science** at the **University of Southern California**.

The assignment specification and dataset were provided by the course instructor, Professor Mohammad Reza Rajati.

All implementation, analysis, visualizations, and written explanations are my own.
