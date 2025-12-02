# Preprocessing and Feature Engineering

This page describes the full preprocessing and feature engineering pipeline used to prepare the CICIDS2018 dataset for machine learning. The steps documented here ensure the dataset is clean, consistent, and fully numeric before model training begins.

---

## Overview

The raw CICIDS2018 CSV files contain inconsistent formatting, mixed data types, missing values, and feature variations between days.  
The preprocessing pipeline addresses these issues through:

- Column name normalization  
- Numeric type conversion  
- Handling of missing and infinite values  
- Label and protocol encoding  
- Ensuring feature consistency across all days  
- Constructing training and testing datasets  
- Scaling the final feature matrix  

This page walks through each step in the order they occur in the pipeline.

---

## 1. Loading All Dataset Files

Each CSV file is loaded into a dictionary for flexible processing. This structure allows each day to be cleaned individually before being combined.

    import pandas as pd
    import os

    base_path = "/content/drive/MyDrive/csv"
    dfs = {}

    for file in os.listdir(base_path):
        if file.endswith(".csv"):
            dfs[file] = pd.read_csv(os.path.join(base_path, file))

Benefits of this approach:

- Problems in one file do not interfere with others  
- Per-day validation and cleaning  
- The training and testing sets can be assembled cleanly  

---

## 2. Column Name Normalization

The raw CSV files contain inconsistent casing, spacing, and symbol usage.

Normalization:

    df.columns = (
        df.columns
            .str.strip()
            .str.lower()
            .str.replace(' ', '_')
    )

Examples:

| Raw Name        | Normalized     |
|-----------------|----------------|
| Flow Duration   | flow_duration  |
| Bwd PSH Flags   | bwd_psh_flags  |
| Fwd Pkts/s      | fwd_pkts/s     |

Normalizing names ensures downstream scripts function correctly.

---

## 3. Converting All Features to Numeric

Many columns contain mixed data types, string artifacts, or whitespace.  
To ensure the dataset is fully numeric:

    safe = ['label', 'protocol']

    for c in df.columns:
        if c not in safe:
            df[c] = pd.to_numeric(df[c], errors='coerce')

Any invalid entries are converted to NaN.

Common causes of conversion failures include:

- String versions of numbers  
- Trailing characters  
- Values like "Infinity", "NaN", or "Nan"  
- Empty string fields  

---

## 4. Handling Missing and Infinite Values

After numeric conversion, each column may contain:

- NaN values  
- Positive or negative infinity  

These are replaced with NaN and then filled:

    df.replace([np.inf, -np.inf], np.nan, inplace=True)
    df.fillna(df.median(numeric_only=True), inplace=True)

Median filling is used because it:

- Is robust to outliers  
- Performs better on skewed data  
- Produces stable feature distributions  

---

## 5. Label and Protocol Encoding

### Encoding Labels

Labels such as:

- BENIGN  
- DoS Hulk  
- Bot  
- SSH-BruteForce  

are encoded as numeric categories:

    df['label'] = df['label'].astype('category').cat.codes

### Encoding Protocol

The protocol column is converted to numeric:

    df['protocol'] = pd.to_numeric(df['protocol'], errors='coerce')

This ensures all features are numeric before scaling and modeling.

---

## 6. Ensuring Feature Consistency Across All Days

Because the raw dataset varies between CSV files, each cleaned file is checked for:

- Matching column sets  
- Matching column order  
- Fully numeric features except label  

If extra or missing columns are found, they are logged and aligned across all files.  
This prevents feature mismatch errors during model training.

---

## 7. Train and Test Dataset Construction

After all days are cleaned, the training and testing datasets are assembled.

### Training Set

    train_days = [
        '02-14-2018.csv',
        '02-15-2018.csv',
        '02-16-2018.csv',
        '02-21-2018.csv',
        '02-22-2018.csv'
    ]

    train_df = pd.concat([dfs[d] for d in train_days], ignore_index=True)

### Testing Set

    test_days = [
        '02-28-2018.csv',
        '03-01-2018.csv',
        '03-02-2018.csv'
    ]

    test_df = pd.concat([dfs[d] for d in test_days], ignore_index=True)

The final training dataset contains approximately 5.2 million flows.

---

## 8. Feature Scaling

Scaling ensures each feature contributes proportionally to the model.  
Standardization is used:

    from sklearn.preprocessing import StandardScaler

    scaler = StandardScaler()
    X_train_scaled = scaler.fit_transform(train_df.drop('label', axis=1))
    X_test_scaled  = scaler.transform(test_df.drop('label', axis=1))

Standardization provides:

- Mean of 0  
- Standard deviation of 1  
- Improved model convergence  
- Reduced dominance of high-range features  

---

## Summary

This preprocessing pipeline ensures that:

- All features are numeric and standardized  
- Labels are encoded  
- Each day in the dataset is aligned and consistent  
- The resulting training and testing sets are clean and reliable  

The next page describes the machine learning model development process, including model selection, training, tuning, and evaluation.

---
