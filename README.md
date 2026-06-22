# Rainfall-Prediction-System
Predict rainfall occurrence using historical weather data through data preprocessing, feature engineering, model training, and evaluation.

# Rainfall Prediction System 🌧️

## Overview

The Rainfall Prediction System is a Machine Learning project that predicts whether rainfall will occur based on historical weather observations. The project uses the Australian Weather dataset and applies data preprocessing, feature engineering, model training, hyperparameter tuning, and performance evaluation techniques to build accurate predictive models.

The objective is to assist in weather forecasting and support decision-making for agriculture, transportation, outdoor activities, and environmental planning.

---

## Dataset

* Dataset: Australian Weather Dataset (WeatherAUS)
* Source: Australian Bureau of Meteorology
* Records: Historical weather observations collected across multiple Australian locations.
* Target Variable:

  * `RainToday` (Yes/No)

### Features Used

* Temperature (MinTemp, MaxTemp)
* Rainfall
* Wind Speed
* Wind Direction
* Humidity
* Pressure
* Cloud Cover
* Sunshine
* Evaporation
* Location-based weather information

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook

---

## Machine Learning Workflow

### 1. Data Preprocessing

* Handling missing values
* Data cleaning
* Feature selection
* Categorical variable encoding
* Numerical feature scaling

### 2. Exploratory Data Analysis (EDA)

* Data inspection
* Feature distribution analysis
* Correlation understanding
* Visualization of weather attributes

### 3. Model Development

#### Random Forest Classifier

* Ensemble-based classification model
* Hyperparameter tuning using GridSearchCV
* Cross-validation for robust performance

#### Logistic Regression

* Baseline classification model
* Comparison against Random Forest performance

### 4. Model Evaluation

Performance evaluated using:

* Accuracy Score
* Classification Report
* Precision
* Recall
* F1-Score
* Confusion Matrix

### 5. Feature Importance Analysis

Feature importance visualization is performed to identify the weather factors that contribute most significantly to rainfall prediction.

---

## Project Structure

```text
Rainfall-Prediction-System/
│
├── FinalProject_AUSWeather.ipynb
├── README.md
├── requirements.txt
└── dataset/
```

---
---

## Results

* Implemented and compared Random Forest and Logistic Regression models.
* Applied cross-validation and hyperparameter tuning.
* Generated confusion matrices and classification reports.
* Analyzed feature importance for model interpretability.

Random Forest demonstrated stronger predictive performance compared to Logistic Regression for rainfall classification.

---

## Future Improvements

* XGBoost implementation
* LightGBM implementation
* Real-time weather API integration
* Web application deployment using Flask or Streamlit
* Model deployment on cloud platforms

---

## Applications

* Agriculture and crop planning
* Weather forecasting
* Disaster preparedness
* Transportation planning
* Environmental monitoring

