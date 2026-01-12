# Flight Delay Prediction — Advanced Machine Learning

**Repository:** AdvML_FlightDelayPrediction  
**Author:** Archie Korale Arachchige Don, Peyton Gibbs, Mrunal Dalvi, Carter St. Geme, Ryota Yokoyama
**Course Context:** Advanced Machine Learning  
**Tools:** Python, Pandas, NumPy, Scikit-learn, XGBoost, Jupyter Notebook  

---

## Project Overview

This project builds and evaluates **machine learning models to predict flight delays** using historical flight data. Flight delays impose significant operational costs on airlines and negatively impact passenger experience. Accurate delay prediction enables better scheduling, proactive resource allocation, and improved customer communication.

The project emphasizes **end-to-end ML workflows**, including data preprocessing, feature engineering, model selection, and performance evaluation.

---

## Objectives

- Clean and preprocess raw flight data for modeling  
- Engineer meaningful features related to time, carrier, and route  
- Train and compare multiple classification models  
- Evaluate performance using standard ML metrics  
- Interpret results to understand key drivers of flight delays  

---

## Modeling Approach

The workflow follows a standard supervised learning pipeline:

1. **Exploratory Data Analysis (EDA)**  
   - Identify delay patterns across airlines, airports, and time of day  
   - Inspect class imbalance and feature distributions  

2. **Feature Engineering**  
   - Encode categorical variables (airline, origin, destination)  
   - Transform time-based features (departure hour, day of week)  
   - Handle missing values and outliers  

3. **Model Training**  
   - Baseline models (e.g., Logistic Regression)  
   - Tree-based models (e.g., Random Forest, Gradient Boosting, XGBoost)  

4. **Evaluation**  
   - Compare models using held-out test data  
   - Tune hyperparameters to improve generalization  

---

## Evaluation Metrics

Model performance is evaluated using:

| Metric | Description |
|------|-------------|
| Accuracy | Overall correctness of predictions |
| Precision | Correctly predicted delays among predicted delays |
| Recall | Ability to identify actual delayed flights |
| F1 Score | Balance between precision and recall |
| ROC-AUC | Ranking quality of probabilistic predictions |

---

## Website for Blog Report
https://medium.com/@mrunaldalvi3798/airline-delay-prediction-using-flight-and-weather-data-4eb4dca6f21a
