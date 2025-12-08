# Preprocessing & Feature Engineering  
### Transforming Raw Flow Data into a Machine-Learning-Ready Feature Matrix

This page documents the complete preprocessing and feature engineering workflow used in the Unified Network Threat Detection System. The CICIDS2018 dataset contains rich flow-level metadata, but the raw CSV files require extensive cleaning and normalization before being suitable for model training. The steps below reflect the **actual implementation** in the project’s preprocessing and training notebooks.

The goals of this stage are to:  
- Standardize column names  
- Ensure all features are numeric  
- Remove invalid or uninformative columns  
- Repair missing and infinite values  
- Encode categorical fields  
- Reduce class imbalance  
- Produce clean, consistent feature matrices for ML

---

## 1. Column Normalization

The raw CICIDS2018 files contain inconsistent naming conventions such as mixed case, trailing whitespace, and spaces within names. All column names are normalized to lowercase with underscores.

    df.columns = df.columns.str.strip().str.lower().str.replace(' ', '_')

This ensures consistent reference across all dataset days and simplifies downstream processing.

---

## 2. Identifying and Protecting Non-Numeric Columns

Some fields (e.g., `label`, `protocol`, `timestamp`) should **not** be numerically converted until specifically encoded.

    non_numeric = ['label', 'label_str', 'protocol', 'day', 'timestamp']

All other columns are candidates for numeric enforcement.

---

## 3. Converting Feature Columns to Numeric

Many CICIDS2018 fields include stray characters, padded whitespace, string digits, or invalid entries. Every feature column (other than protected ones) is converted using safe coercion:

    for c in df.columns:
        if c not in non_numeric:
            df[c] = pd.to_numeric(df[c].astype(str).str.strip(), errors='coerce')

Any value that cannot be interpreted as a number becomes `NaN`, which is repaired in later steps.

---

## 4. Dropping the Timestamp Column

Timestamps can create leakage because models may learn to “recognize” specific time patterns rather than attack behaviors. To prevent memorization and ensure fair generalization, the timestamp column is removed:

    if 'timestamp' in df.columns:
        df = df.drop(columns=['timestamp'])

---

## 5. Removing Constant or Uninformative Columns

Some columns in the dataset contain the same value for every row (often all zeros). These provide no meaningful signal to the model and are dropped.

    zero_cols = [c for c in df.columns if df[c].nunique() == 1]
    df = df.drop(columns=zero_cols)

Removing constant columns reduces dimensionality and avoids unnecessary noise in the feature set.

---

## 6. Handling Missing and Infinite Values

Flow-derived metrics can produce infinite values (e.g., byte rates dividing by zero). These are replaced with `NaN`, then all missing values are filled with median numeric values:

    df.replace([np.inf, -np.inf], np.nan, inplace=True)
    df.fillna(df.median(numeric_only=True), inplace=True)

Median imputation works well for skewed traffic distributions and avoids distorting typical flow behavior.

---

## 7. Label Encoding

The dataset originally stores labels as strings (e.g., *DoS Hulk*, *FTP-BruteForce*). To support supervised learning, labels are mapped to integer category codes using a consistent encoder:

    df['label_str'] = df['label'].astype(str)
    df['label'] = label_encoder.fit_transform(df['label_str'])

The label encoder is preserved and exported for inference-time decoding.

---

## 8. Protocol Conversion

Protocol IDs appear as numeric strings and must be converted safely:

    df['protocol'] = pd.to_numeric(df['protocol'], errors='coerce')

This guarantees compatibility with the scaler and classifier.

---

## 9. Reducing Class Imbalance by Dropping Extremely Rare Classes

Some attack categories in CICIDS2018 appear fewer than a few dozen times. These classes destabilize the classifier and produce unreliable decision boundaries. The project removes a small number of the rarest classes based on label frequency:

    drop_labels = label_counts.head(4).index.tolist()
    df = df[~df['label'].isin(drop_labels)]

While SMOTE provides balancing for remaining classes, removing statistically insignificant labels prevents overfitting to noise.

---

## 10. Creating the Final Feature Matrix

After cleaning, the following steps prepare the final **X** (features) and **y** (labels):

- Drop `label`, `timestamp`, and other non-feature columns  
- Apply numeric conversion on all remaining fields  
- Replace any remaining anomalies  
- Store the feature list for reproducibility  

    cols_to_drop = ['label', 'label_str', 'timestamp', 
                    'flow_id', 'src_ip', 'dst_ip', 
                    'source_ip', 'destination_ip']

    X = df.drop(columns=cols_to_drop, errors='ignore')
    y = df['label']

---

## 11. Feature Scaling

To prevent features with large numeric ranges from dominating the model, the project applies **standardization**:

    scaler = StandardScaler()
    X_scaled = scaler.fit_transform(X)

This results in a centered feature distribution with unit variance—crucial for models like Logistic Regression and beneficial for Random Forest.

---

## 12. Summary of Preprocessing Outputs

After all steps, the system produces:

- **Cleaned dataframes** with uniform structure  
- **Fully numeric feature matrices** suitable for ML  
- **Label-encoded target vectors**  
- **A stored label encoder** for decoding predictions  
- **Consistent feature naming across all dataset days**  
- **Reduced noise** from constant columns and corrupted values  
- **Balanced class distribution** ready for model tuning  

These outputs serve as the foundation for the model development stage, where stratified sampling, SMOTE balancing, and hyperparameter tuning are applied.

---

## Next Step

Continue to **Model Development** to see how the cleaned dataset is used to train and evaluate multiclass classifiers with optimized performance.

