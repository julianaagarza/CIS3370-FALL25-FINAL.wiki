# Dataset Loading & Verification  
### Ensuring Consistent, Reliable Input Before Preprocessing

This page explains how the project loads all CICIDS2018 dataset files, validates column consistency across days, and prepares the data for the preprocessing pipeline. These steps ensure that the machine learning workflow operates on a clean, structurally uniform dataset, avoiding common issues such as missing columns, mismatched feature sets, or inconsistent formatting.

---

## Purpose of This Stage

Although CICIDS2018 appears uniform, each CSV file originates from different capture days and may contain:

- Columns in different orders  
- Hidden whitespace or formatting differences  
- Unexpected mixed data types  
- Columns that only appear in certain days  
- Rare “corrupted” fields or non-numeric strings  

Before preprocessing, it is essential to verify that **all dataset files share the same feature schema**. Failing to do so can lead to invalid model training, NaN explosions, or subtle errors that only appear during inference.

This verification step creates a stable foundation for feature engineering and model development.

---

## 1. Loading the Dataset Files

All dataset CSVs are stored in Google Drive and imported into Colab. Each file is read into a dictionary for easy per-day comparisons.

    from google.colab import drive
    drive.mount('/content/drive')

    import os
    import pandas as pd

    folder_path = '/content/drive/MyDrive/idsprojectcsvs'
    dfs = {}

    for fname in os.listdir(folder_path):
        if fname.endswith('.csv'):
            path = os.path.join(folder_path, fname)
            dfs[fname] = pd.read_csv(path)

Each dictionary entry corresponds to a full capture day from CICIDS2018.  
This structure enables clean verification for every individual dataset before merging.

---

## 2. Collecting Column Names from Each File

To confirm structural consistency, the project inspects every dataset file and extracts its set of columns:

    column_names = {name: df.columns.tolist() for name, df in dfs.items()}

This allows the pipeline to compare:

- Whether any file is missing required columns  
- Whether a file has extra columns not present in others  
- Whether column naming inconsistencies exist  

---

## 3. Checking for Missing or Extra Columns

The next step creates a unified set of all columns across all files and compares each dataset against it:

    all_columns = set()
    for name, columns in column_names.items():
        all_columns.update(columns)

    for name, columns in column_names.items():
        missing_columns = list(all_columns - set(columns))
        extra_columns = list(set(columns) - all_columns)
        print(f"DataFrame: {name}")
        print(f"  Missing columns: {missing_columns}")
        print(f"  Extra columns: {extra_columns}")
        print("-" * 20)

For this project, **all dataset files aligned correctly**, meaning:

- No missing columns  
- No dataset-specific extra fields  
- No structural mismatches  

This confirms that the dataset is safe to preprocess.

---

## 4. Verifying Data Integrity Across Days

After confirming column structure, summary statistics were reviewed for each dataset:

    for name, df in dfs.items():
        print(name, df.describe().T[['count','mean','std','min','max']].head(25))

This helps detect:

- Inconsistent feature ranges  
- Columns with constant values  
- Outliers that may require normalization  
- Unexpected data types  

Although deeper fixes occur during preprocessing, this step ensures there are no major anomalies that would break the pipeline.

---

## 5. Why Verification Matters

Without this step, machine learning models may:

- Fail due to shape mismatches  
- Receive unexpected NaN/Inf values  
- Train on inconsistent feature structures  
- Produce invalid predictions during inference  

By validating the dataset early, the pipeline guarantees:

- **Predictable preprocessing behavior**  
- **Reproducible training results**  
- **Robustness across all dataset days**  

This step acts as the foundation for the subsequent preprocessing and feature engineering stages.

---
