#  Parkinson's Disease Prediction Using Machine Learning

##  Project Overview

Parkinson's Disease Prediction is a machine learning-based healthcare project developed to predict whether a person is affected by Parkinson's disease using patient-related genetic and medical features.

The project applies various machine learning techniques including data preprocessing, feature selection, class balancing, model training, and hyperparameter tuning to build an efficient prediction model.

The main objective of this project is to assist in early detection of Parkinson's disease using artificial intelligence and machine learning approaches.

---

#  Objectives

- Predict Parkinson's disease using machine learning algorithms
- Perform data preprocessing and feature engineering
- Handle imbalanced medical datasets
- Select important features for better prediction
- Compare different machine learning models
- Evaluate model performance using multiple metrics

---

#  Features

##  Data Preprocessing

The project performs:

- Handling categorical data
- Label Encoding
- Feature scaling using StandardScaler
- Removing unnecessary features
- Dataset splitting into training and testing data


##  Data Balancing

Since medical datasets may contain unequal class distribution, **SMOTE (Synthetic Minority Oversampling Technique)** is applied to balance the dataset.

Benefits:

- Improves minority class prediction
- Reduces bias during model training


##  Feature Selection

Important features are selected using:

- SelectKBest
- ANOVA F-test


##  Machine Learning Models

The project explores multiple classification algorithms:

- XGBoost Classifier
- Random Forest
- Support Vector Machine (SVM)


##  Hyperparameter Optimization

The project uses:

- GridSearchCV
- RandomizedSearchCV

to find the best model parameters and improve prediction performance.

---

#  Technologies Used

## Programming Language

- Python


## Libraries Used

### Data Processing

- Pandas
- NumPy


### Machine Learning

- Scikit-learn
- XGBoost
- Imbalanced-learn


### Data Visualization

- Matplotlib
- Seaborn


### Development Environment

- Jupyter Notebook

---

# 📂 Project Structure

```
Parkinsons-Disease-Prediction
│
├── project.ipynb
│
├── dataset
│     └── parkinsons_genetics_only_1000.csv.xlsx
│
├── README.md
│
└── requirements.txt
```

---

#  Dataset Information

The dataset contains patient-related features used for Parkinson's disease classification.

Target Variable:

```
Diagnosis_PD
```

Dataset split:

| Data | Samples |
|---|---:|
| Training Data | 800 samples |
| Testing Data | 200 samples |

Total Features Used:

- 41 features after preprocessing

---

#  Machine Learning Workflow

```
             Dataset
                |
                ↓
        Data Preprocessing
                |
                ↓
          Label Encoding
                |
                ↓
        Feature Selection
                |
                ↓
          Data Scaling
                |
                ↓
             SMOTE
                |
                ↓
      Machine Learning Models
                |
                ↓
      Hyperparameter Tuning
                |
                ↓
        Model Evaluation
                |
                ↓
       Parkinson Prediction
```

---

#  Data Preprocessing Steps

## 1. Data Loading

The dataset is loaded using Pandas.

```python
pd.read_excel()
```

---

## 2. Encoding

Categorical features are converted into numerical values using:

```
LabelEncoder
```

---

## 3. Feature Scaling

Features are normalized using:

```
StandardScaler
```

---

## 4. Handling Imbalanced Data

SMOTE is applied to balance the training dataset.

Before SMOTE:

```
Training Samples: 800
```

After SMOTE:

```
Training Samples: 854
```

---

#  Model Implementation

## XGBoost Classifier

XGBoost was used as the primary classification model because of its high performance on structured datasets.

Hyperparameters optimized:

- Learning rate
- Maximum depth
- Number of estimators
- Subsample ratio
- Column sampling ratio


---

#  Model Performance

After hyperparameter tuning, the optimized XGBoost model achieved:

| Metric | Score |
|---|---:|
| Accuracy | 91.58% |
| Precision | 91.15% |
| Recall | 91.05% |
| F1 Score | 90.58% |

---

#  Evaluation Metrics

The models are evaluated using:

## Accuracy

Measures the overall correctness of predictions.

## Precision

Measures how many predicted positive cases are actually positive.

## Recall

Measures how many actual positive cases are correctly identified.

## F1 Score

Balances precision and recall.

## ROC-AUC

Measures classification performance across different thresholds.

---

#  Results Comparison

| Model | Accuracy |
|---|---:|
| XGBoost | 91.58% |
| Random Forest | 50.50% |
| SVM | 43.00% |

XGBoost provided the best performance among the evaluated models.

---

#  Requirements

Create a file named:

```
requirements.txt
```

Add:

```
pandas
numpy
scikit-learn
xgboost
imbalanced-learn
matplotlib
seaborn
openpyxl
jupyter
```

---

#  Concepts Implemented

- Machine Learning Classification
- Data Preprocessing
- Feature Engineering
- Feature Selection
- Handling Imbalanced Data
- SMOTE Algorithm
- Model Training
- Hyperparameter Optimization
- Performance Evaluation

---

#  Future Enhancements

Future improvements:

- Develop a web application using Flask/FastAPI
- Add real-time patient prediction
- Deploy model using cloud platforms
- Add deep learning models
- Integrate medical databases
- Improve feature extraction
- Build a user-friendly healthcare dashboard

---

#  Disclaimer

This project is developed for educational purposes only.

The prediction system should not be considered a replacement for professional medical diagnosis.

---

#  Author

**Jyoshitha**
