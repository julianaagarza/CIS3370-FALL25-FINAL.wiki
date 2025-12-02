# Project Overview

This Wiki contains the full documentation for the Machine Learning Intrusion Detection System (IDS) built using the CICIDS2018 dataset. It explains the data preprocessing pipeline, feature engineering process, model development, explainability methodology, Elasticsearch integration, and Kibana visualization.

This documentation expands on the general overview in the README by providing detailed, step-by-step explanations of each major component in the project.

---

## Contents

- Introduction
- Dataset Overview
- Environment Setup
- Preprocessing and Feature Engineering
- Model Development
- Feature Selection and Explainability
- Elasticsearch Integration
- Kibana Dashboard Guide
- Final Results and Evaluation
- Appendix and References

---

## Introduction

This project implements a machine learning based IDS designed to detect malicious encrypted network traffic. It includes:

- End-to-end preprocessing  
- Feature engineering  
- Model training with Random Forest or XGBoost  
- SHAP explainability for model interpretation  
- Export of predictions and explanations to Elasticsearch  
- Visualization of results in Kibana  

The aim is to build an interpretable and effective detection system capable of identifying malicious flows and explaining why each prediction was made.

---

## Dataset Summary

The project uses selected labeled CSV files from the CICIDS2018 dataset.

Training dataset:

- 02-14-2018  
- 02-15-2018  
- 02-16-2018  
- 02-21-2018  
- 02-22-2018  

Testing and evaluation dataset:

- 02-28-2018  
- 03-01-2018  
- 03-02-2018  

Each file contains approximately 80 flow-based numeric features along with labels for benign and malicious traffic.

More detail is provided in the Dataset Overview page.

---

## Documentation Map

Below is an outline of the Wiki pages and what each one covers.

### Environment Setup
Instructions for preparing the Colab environment, installing dependencies, and preparing the dataset.

### Dataset Overview
Descriptions of the selected days, label distribution, and known issues with the raw dataset.

### Preprocessing and Feature Engineering
Full explanation of the preprocessing pipeline, including column normalization, numeric conversion, NaN handling, and scaling.

### Model Development
Model selection, hyperparameter tuning, training, evaluation metrics, and confusion matrix details.

### Feature Selection and Explainability
Permutation importance workflow and SHAP explainability for understanding model behavior.

### Elasticsearch Integration
Steps for exporting predictions to Elasticsearch and verifying indexed data.

### Kibana Dashboard Guide
Instructions for how the dashboard is structured, including alerts, distributions, SHAP panels, and time-series views.

### Final Results and Evaluation
Summaries of performance results, SHAP insights, limitations, and conclusions.

### Appendix
Reference materials, supporting diagrams, definitions, and additional documentation.

---

## Team Members

- Sarah Steadham  
- Juliana Garza  

---

## How to Use This Wiki

You may read the pages in order or jump directly to any section you need.  
Each page documents a specific part of the pipeline and is designed to stand alone, while still contributing to the complete end-to-end workflow.

---

