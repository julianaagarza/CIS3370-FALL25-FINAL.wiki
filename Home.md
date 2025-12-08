# Unified Network Threat Detection System  
### Real-Time Multiclass Classification with Machine Learning and ELK Stack

This project implements a complete network intrusion detection workflow built around the **CICIDS2018** dataset. The system ingests raw flow-based network telemetry, transforms it through a structured preprocessing and feature-engineering pipeline, and applies a tuned machine learning classifier to identify multiple categories of malicious activity. Final predictions and metadata are exported into **Elasticsearch**, where a customized **Kibana dashboard** provides real-time visualization for analysts.

The goal of this project is to demonstrate a modern, end-to-end threat detection pipeline suitable for environments where traffic is encrypted or where traditional signature-based firewalls fail to detect subtle behavioral anomalies.

---

## Project Objectives

- Build a centralized detection system capable of identifying **multiple attack families**, not just binary “benign vs malicious.”
- Develop a reliable preprocessing and feature standardization workflow for handling the complexities of the CICIDS2018 dataset.
- Train, tune, and evaluate machine learning models capable of identifying structured attack behaviors from flow-based metadata.
- Export enriched predictions and metadata into an Elasticsearch index for downstream SOC analysis.
- Construct a Kibana dashboard that provides:
  - Attack classification results  
  - Traffic distribution patterns  
  - Model confidence levels  
  - Visual summaries for SOC investigation workflows  

---

## System Architecture Overview

The full detection pipeline consists of four integrated stages:

1. **Data Acquisition & Verification**  
   Daily flow-based CSV files from CICIDS2018 are loaded, validated for structural consistency, and prepared for preprocessing.

2. **Preprocessing & Feature Engineering**  
   Column normalization, numeric conversion, missing value repair, class balancing, and feature scaling ensure the dataset is clean and ML-ready.

3. **Model Development & Evaluation**  
   A supervised multiclass model is trained using stratified sampling, SMOTE balancing, and hyperparameter tuning. Performance is measured using accuracy, macro/weighted F1, ROC-AUC, and confusion matrices.

4. **Elasticsearch + Kibana Integration**  
   Final predictions, flow context, and model metadata are indexed in Elasticsearch. Kibana provides the analysis layer, allowing interactive dashboards and time-series exploration.

---

## Dataset Summary (CICIDS2018)

This project uses selected days from the CICIDS2018 dataset. These days are grouped into:

- **Training days:**  
  02-14-2018, 02-15-2018, 02-16-2018, 02-21-2018, 02-22-2018

- **Testing days:**  
  02-28-2018, 03-01-2018, 03-02-2018

Each dataset file contains approximately 80 flow-based features, including:

- packet counts  
- byte rates  
- timing intervals  
- packet flags  
- flow behavior statistics  

This structure allows detection of many different attack vectors—even without payload inspection.

---

## Machine Learning Detection Capabilities

After preprocessing and class consolidation, the system performs **multiclass classification** across several behavioral categories such as:

- Brute Force  
- DoS / DDoS  
- Botnet activity  
- Web application attacks  
- Infiltration  
- Benign traffic  

The final model achieves high accuracy and stable performance across both validation and held-out test sets, making it suitable for real-time SOC environments.

---

## Documentation Structure

This Wiki provides high-level guidance for understanding how the system works:

- **Environment Setup** — How to run the project in Google Colab  
- **Dataset Overview** — What data is used and how it is structured  
- **Dataset Loading & Verification** — Ensuring consistent input across all days  
- **Preprocessing & Feature Engineering** — How raw flow data becomes structured ML features  
- **Model Development** — Training, tuning, and evaluating the classifier  
- **Elasticsearch Integration Pipeline** — Exporting predictions into an index  
- **Kibana Dashboard Guide** — Building analyst-ready visualizations  
- **Final Results & Evaluation** — Model performance and key findings  

More detailed, technical write-ups (including full code explanations) appear in the `/Documentation` directory of the main repository.

---

## Team

- **Sarah Steadham**  
- **Juliana Garza**

---

## Quick Start (Colab)

To begin working with the system:

    git clone https://github.com/julianaagarza/CIS3370-FALL25-FINAL
    cd CIS3370-FALL25-FINAL

Open the notebooks inside the `/notebooks` directory and follow the Environment Setup page for required installations.

---

This project demonstrates how machine learning, data engineering, and SIEM tools can be combined to detect and visualize modern network threats in a structured, reproducible, and scalable manner.

