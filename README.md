# Intrusion Detection System

This project implements a **Machine Learning-based Intrusion Detection System (IDS)** designed to detect and classify network attacks. The model leverages the **KDD Cup 1999 dataset**, which is a benchmark dataset for evaluating intrusion detection techniques.

The pipeline performs **data preprocessing, feature engineering, encoding, correlation analysis, visualization**, and **attack classification** using machine learning algorithms.


## Overview

Network security is a major concern in today’s digital world. An **Intrusion Detection System (IDS)** monitors network traffic to detect malicious activities or policy violations.  
This project demonstrates a full **data-to-decision pipeline** for intrusion detection using traditional ML methods.


## About IDS

An **Intrusion Detection System (IDS)** is a security mechanism that monitors network traffic for suspicious behavior and alerts system administrators about possible intrusions.  
There are two main types:

- **Host-based IDS (HIDS):** Monitors individual devices.
- **Network-based IDS (NIDS):** Monitors network packets across the system.

This project focuses on **NIDS**, using network-level features from the KDD Cup dataset.

## Directory Structure

```md
Intrusion Detection System/
│
├── data/
│   ├── kddcup.data_10_percent_corrected
│   ├── kddcup.data.corrected
│   ├── kddcup.names
│   └── training_attack_types
│
├── pipeline.ipynb   
├── requirements.txt     
├── .gitignore            
└── README.md 

```

> Download the data from [Kaggle](https://www.kaggle.com/datasets/galaxyh/kdd-cup-1999-data) and create data folder manually.

## Tech Stack

| Category | Technologies |
|-----------|---------------|
| Programming Language | Python |
| Libraries | NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn |
| Environment | Jupyter Notebook |
| Dataset | [KDD Cup 1999 Dataset](https://www.kaggle.com/datasets/galaxyh/kdd-cup-1999-data) |

## Workflow

1. **Dataset Loading**  
   - Reads KDD Cup 99 dataset and metadata.
2. **Data Preprocessing**  
   - Cleans data, handles categorical and numerical variables.  
   - Drops unnecessary columns and handles missing values.
3. **Feature Encoding**  
   - Label encoding and one-hot encoding of categorical features.
4. **Exploratory Data Analysis (EDA)**  
   - Visualizes class imbalance, feature distributions, and correlations.
5. **Model Training & Evaluation**  
   - Trains ML models (e.g., Logistic Regression, Decision Tree, Random Forest, etc.)  
   - Evaluates accuracy.

## Results

#### Naive Bayes
- Train Accuracy: **88.12%**, Test Accuracy: **88.10%**
- Training Time: 0.5046s, Testing Time: 1.0506s

#### Decision Tree
- Train Accuracy: **99.39%**, Test Accuracy: **99.39%**
- Training Time: 0.7707s, Testing Time: 0.0712s

#### Random Forest
- Train Accuracy: **100.00%**, Test Accuracy: **99.97%**
- Training Time: 6.2678s, Testing Time: 0.9377s

#### Gradient Boosting
- Train Accuracy: **99.94%**, Test Accuracy: **99.93%**
- Training Time: 190.5950s, Testing Time: 3.4333s

#### SVM
- Train Accuracy: **99.88%**, Test Accuracy: **99.87%**
- Training Time: 722.5409s, Testing Time: 128.4273s

#### Logistic Regression
- Train Accuracy: **99.36%**, Test Accuracy: **99.37%**
- Training Time: 5.5674s, Testing Time: 0.0763s