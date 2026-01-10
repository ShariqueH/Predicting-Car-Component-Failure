# Predicting Car Component Failure (Predictive Maintenance)

This project applies data analytics and machine learning techniques to predict car component (machine) failure using operational sensor data. The goal is to demonstrate how predictive maintenance approaches can help reduce unplanned downtime and improve reliability in automotive and manufacturing environments.

##Project Overview

Unexpected component failures can lead to costly downtime and safety risks. By leveraging sensor data such as temperature, torque, rotational speed, and tool wear, this project builds and evaluates machine learning models that estimate the likelihood of component failure before it occurs.

The project follows a complete, end-to-end data analytics workflow:
- Data understanding and validation  
- Exploratory data analysis (EDA)  
- Feature engineering and leakage prevention  
- Machine learning modeling  
- Evaluation and interpretation of results

##Dataset

- **Dataset:** AI4I 2020 Predictive Maintenance Dataset  
- **Source:** Kaggle  

To reproduce the project:
1. Download the dataset from Kaggle  
2. Place `ai4i2020.csv` inside `data/raw/`

##Methodology

- Baseline model: Logistic Regression (interpretable benchmark)  
- Advanced model: Random Forest (captures non-linear relationships)  
- Target variable: Machine failure (binary classification)  
- Class imbalance handling: Stratified split and class-weighted models  
- Evaluation metrics: Recall, Precision, F1-score, ROC-AUC, Precision–Recall  

Special care was taken to avoid **data leakage** by excluding identifier columns and failure mechanism flags from the model inputs.

##Key Results

- Random Forest outperformed Logistic Regression in detecting failure events  
- Tool wear, process temperature, and torque were the most influential predictors  
- Precision–Recall analysis proved more informative than accuracy due to class imbalance  

These results confirm the suitability of machine learning for predictive maintenance tasks in automotive contexts.

##Future Work

- Incorporating time-series sensor data  
- Cost-sensitive modeling based on maintenance and downtime costs  
- Real-time deployment within production monitoring systems  
- Integration of additional operational and maintenance data sources  
