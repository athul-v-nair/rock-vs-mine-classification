# Rock vs Mine Classification using Machine Learning

## Overview

This repository contains a machine learning project that classifies SONAR signals as either **Rock (R)** or **Mine (M)**.  
It is a **binary classification problem** using structured numerical data and classical supervised learning algorithms.

The project is implemented in Python using **scikit-learn** and demonstrated through a Jupyter Notebook.

---

## Problem Statement

Given 60 numerical features extracted from SONAR signal returns, predict whether the detected object is:
- **Rock (R)**  
- **Mine (M)**  

This problem is commonly used to benchmark classification algorithms on small, high-dimensional datasets.

---

## Dataset

- **File**: `sonar_data.csv`
- **Samples**: 208
- **Features**: 60 numeric attributes
- **Target Column**: 1 categorical label (`R` or `M`)

Each feature represents the energy of a SONAR signal at a specific frequency band.  
All values are already normalized between 0 and 1.


---

## Models Used

The following supervised learning models are trained and evaluated:

1. **Logistic Regression**
2. **Decision Tree Classifier**
3. **Random Forest Classifier**

All models are implemented using `scikit-learn`.

---

## Machine Learning Workflow

1. **Data Loading**
   - Dataset loaded using Pandas
   - No missing values
   - No additional preprocessing required

2. **Feature / Label Split**
   - Features: first 60 columns
   - Labels: last column

3. **Train–Test Split**
   - 80% training
   - 20% testing
   - Stratified split to preserve class balance

4. **Model Training**
   - Each model trained independently on the same training data

5. **Evaluation**
   - Metric: **Accuracy**
   - Performance measured on both training and test sets

---

## Results Summary

| Model               | Training Accuracy | Test Accuracy |
|--------------------|-------------------|---------------|
| Logistic Regression | High              | Strong        |
| Decision Tree       | Very High         | Lower (Overfitting) |
| Random Forest       | High              | Best Overall  |

### Key Observations
- Decision Trees tend to overfit on small datasets.
- Random Forest provides better generalization.
- Logistic Regression performs well despite its simplicity.

---

## Technologies Used

- Python 3
- NumPy
- Pandas
- scikit-learn
- Jupyter Notebook

---