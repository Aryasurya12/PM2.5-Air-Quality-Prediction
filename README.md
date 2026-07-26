# 🌫️ PM2.5 Air Quality Prediction using Machine Learning

A machine learning project for analysing and predicting **PM2.5 air pollution levels** using meteorological and temporal features.

The project explores relationships between environmental conditions and PM2.5 concentration through **exploratory data analysis, statistical analysis, feature engineering, and multiple regression algorithms**.

---

## 📌 Project Overview

Air pollution is one of the major environmental challenges affecting human health and quality of life.

**PM2.5** refers to fine particulate matter with a diameter of **2.5 micrometres or smaller**. Because these particles are extremely small, they can remain suspended in the atmosphere and significantly affect air quality.

This project uses historical air-quality and meteorological data to study PM2.5 patterns and develop machine-learning models capable of predicting PM2.5 concentrations.

---

## 🎯 Objectives

- Understand the structure and quality of the air-quality dataset
- Handle missing and inconsistent data
- Perform exploratory data analysis (EDA)
- Study temporal and seasonal PM2.5 patterns
- Analyse relationships between meteorological variables and PM2.5
- Engineer useful features for prediction
- Train multiple regression models
- Compare models using standard regression metrics
- Identify the best-performing model

---

## 🔍 Project Workflow

### 1. Data Understanding

The dataset is first explored to understand:

- Dataset dimensions
- Feature types
- Missing values
- Statistical properties
- Target-variable behaviour

### 2. Data Preprocessing

The data preprocessing pipeline includes cleaning the dataset and preparing the features for machine-learning analysis.

### 3. Exploratory Data Analysis

Several visualisations and statistical analyses are used to understand patterns within the dataset.

The analysis includes:

- PM2.5 distribution
- Correlation analysis
- Temporal trends
- Seasonal behaviour
- Meteorological relationships
- Autocorrelation analysis

### 4. Feature Engineering

Relevant temporal and environmental features are prepared to improve the predictive capability of the models.

### 5. Machine Learning

Four regression approaches are compared:

- Multiple Linear Regression
- Random Forest Regressor
- XGBoost Regressor
- Decision Tree Regressor

### 6. Model Evaluation

Models are evaluated using:

- **Mean Absolute Error (MAE)**
- **Mean Squared Error (MSE)**
- **Root Mean Squared Error (RMSE)**
- **R² Score**

---

## 📊 Model Performance

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Multiple Regression | 50.3587 | 64.4613 | 0.3345 |
| **Random Forest** | **20.1334** | **30.5989** | **0.8500** |
| XGBoost | 28.4171 | 39.6023 | 0.7488 |
| Decision Tree | 24.3460 | 43.3281 | 0.6993 |

---

## 🏆 Best Performing Model

### Random Forest Regressor

The **Random Forest Regressor** achieved the strongest performance among the evaluated models:

- **R² Score:** 0.8500
- **MAE:** 20.1334
- **RMSE:** 30.5989

The results indicate that ensemble-based nonlinear models were considerably more effective than the linear regression approach for this dataset.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Statsmodels
- Jupyter Notebook

---

## 🚀 Running the Project

### 1. Clone the Repository

```bash
git clone <repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd PM2.5-Air-Quality-Prediction
```

### 3. Install Required Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook PM2_5_AirQuality.ipynb
```

Run the notebook cells sequentially to reproduce the complete analysis and machine-learning workflow.

---

## 💡 Key Learning Outcomes

Through this project, I gained practical experience in:

- Data preprocessing and cleaning
- Exploratory Data Analysis (EDA)
- Feature engineering
- Regression modelling
- Ensemble machine learning
- Model evaluation
- Statistical analysis
- Data visualisation
- Comparing multiple machine-learning algorithms

---

## 📦 Requirements

The project uses the following Python libraries:

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
xgboost
statsmodels
jupyter
```

Install all dependencies using:

```bash
pip install -r requirements.txt
```

---

## 📊 Dataset

The dataset used for this project contains historical **PM2.5 air-quality measurements** along with meteorological and temporal information.

The data is used to analyse pollution patterns and train machine-learning models for PM2.5 prediction.

The original dataset is not redistributed in this repository.

Please refer to the project notebook for the expected dataset structure and preprocessing pipeline.

---

## 👩‍💻 Author

**Arya Suryavanshi**

Electronics & Computer Science Engineering

Interested in **Software Development, Artificial Intelligence, and Machine Learning**.
