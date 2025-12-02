# Environment Setup

This page explains how to prepare the environment used for data preprocessing, model development, explainability, and Elasticsearch export. The project uses Google Colab for execution, along with a small number of required Python libraries.

---

## Overview

The environment setup includes:

- Accessing Google Colab  
- Installing all required Python packages  
- Mounting Google Drive  
- Locating the CICIDS2018 CSV files  
- Verifying that the dataset is available and readable  

All steps on this page are required before running preprocessing, feature engineering, or model training.

---

## 1. Open Google Colab

The project is designed to run in Google Colab for consistency and ease of use. You may either:

- Upload the notebook manually, or  
- Access it directly from GitHub if your repository is connected  

Open or upload your main training notebook (for example, `model_training.ipynb`).

---

## 2. Install Required Python Dependencies

Run the following command in a Colab code cell to install the necessary packages:

    !pip install pandas numpy scikit-learn shap matplotlib seaborn elasticsearch xgboost

These libraries support:

- Data cleaning and numerical processing  
- Machine learning model development  
- SHAP explainability  
- Plotting and visualization  
- Exporting results to Elasticsearch  

---

## 3. Mount Google Drive

Mount your Google Drive so the notebook can access your dataset files.

Run:

    from google.colab import drive
    drive.mount('/content/drive')

Once mounted, your Drive will be accessible at:

    /content/drive/

---

## 4. Dataset Location

Place your CICIDS2018 CSV files in an accessible folder in Google Drive.

For example:

    /content/drive/MyDrive/csv/

You may use any folder name.  
All scripts and notebooks should be updated to reference the correct path.

Example reference in code:

    base_path = "/content/drive/MyDrive/csv"

---

## 5. Verify Dataset Files

Use Python to confirm that your CSV files are visible and readable:

    import os

    base_path = "/content/drive/MyDrive/csv"
    print(os.listdir(base_path))

You should see multiple `*.csv` files corresponding to the selected CICIDS2018 days used for training and testing.

If the list is empty:

- Confirm that Drive is mounted correctly  
- Check the folder path spelling  
- Ensure files are actually located in that folder  

---

## 6. Optional: Increase RAM in Colab

CICIDS2018 files are large, and some operations may require more memory.

You may request additional RAM in Colab through:

- Runtime  
- Change runtime type  
- Request additional RAM (if prompted during execution)  

This can be useful during preprocessing or model building stages.

---

## 7. Summary

After completing the steps above, your environment should be fully prepared to run:

- Preprocessing  
- Feature engineering  
- Model training  
- SHAP explainability  
- Export to Elasticsearch  
- Dashboard visualization  

The next page of the Wiki explains the dataset in more detail.

---
