# Model Development  
### Training, Tuning, and Evaluating the Unified Multiclass Classifier

This page explains how the cleaned CICIDS2018 dataset is transformed into a multiclass intrusion detection model. The process includes stratified sampling, class balancing, hyperparameter tuning, and final evaluation on held-out data. The goal is to develop a reliable, high-performance classifier capable of identifying several distinct attack categories based on flow-level metadata.

The model development stage focuses solely on the machine learning workflow—**how the model is built**, not how the data is cleaned (covered in the preprocessing page).

---

## 1. Defining the Training Subset

The project uses five CICIDS2018 capture days as the training source data. After preprocessing and class consolidation, the remaining dataset contains several million rows. To make tuning computationally feasible within Colab while maintaining representative class proportions, a stratified sample of **100,000 rows** is used for model training.

This approach maintains the class distribution while enabling efficient hyperparameter search.

---

## 2. Creating Train, Validation, and Test Splits

A two-stage stratified split ensures consistent representation across all stages:

1. **Train+Val vs. Test**  
   A portion of the data is held out as the final evaluation set.

2. **Train vs. Validation**  
   Used during model fitting and hyperparameter selection.

    X_trainval, X_test, y_trainval, y_test = train_test_split(
        X, y, test_size=0.20, stratify=y, random_state=42
    )

    X_train, X_val, y_train, y_val = train_test_split(
        X_trainval, y_trainval, test_size=0.20, stratify=y_trainval, random_state=42
    )

This guarantees that all attack categories appear proportionally across all subsets.

---

## 3. Addressing Class Imbalance with SMOTE

Even after dropping the rarest classes, the dataset remains imbalanced. To improve boundary formation and avoid majority-class dominance, **SMOTE (Synthetic Minority Oversampling Technique)** is applied *only to the training split*.

A key implementation detail is the placement within the pipeline:

- SMOTE → Scaling → Classifier  
- Only applied during training  
- Stratified sampling preserves proportionality in validation and test sets  

    smote = SMOTE(k_neighbors=5, random_state=42)

This configuration avoids leakage by preventing synthetic samples from influencing validation or test metrics.

---

## 4. Pipeline Architecture

An imbalanced-learn pipeline orchestrates SMOTE, scaling, and the classifier into a unified workflow:

    pipe_rf = ImbPipeline([
        ('smote', smote),
        ('scaler', StandardScaler()),
        ('clf', RandomForestClassifier(
            class_weight='balanced',
            random_state=42,
            n_jobs=1
        ))
    ])

A second pipeline using logistic regression is trained as a baseline comparator.

Both pipelines inherit identical preprocessing logic, ensuring fair performance comparison.

---

## 5. Hyperparameter Tuning (RandomizedSearchCV)

A randomized search explores a concise but meaningful space of Random Forest hyperparameters:

- number of trees  
- maximum depth  
- feature subsampling strategy  
- minimum split threshold  

This achieves strong results without excessive computational cost.

    param_dist = {
        'clf__n_estimators': [100, 150, 200],
        'clf__max_depth': [10, 15, 20, None],
        'clf__max_features': ['sqrt', 'log2', 0.3, 0.5],
        'clf__min_samples_split': [2, 4, 8],
    }

    rand_search = RandomizedSearchCV(
        pipe_rf,
        param_distributions=param_dist,
        n_iter=5,
        scoring='f1_weighted',
        cv=StratifiedKFold(n_splits=3, shuffle=True, random_state=42),
        n_jobs=1,
        random_state=42
    )

The Random Forest selected by the search becomes the project’s tuned production model.

---

## 6. Baseline Model: Logistic Regression

To benchmark the benefits of tree-based methods, a logistic regression classifier is trained using the same SMOTE and scaling configuration.

This model is not expected to match Random Forest performance due to nonlinear interactions in flow data, but it provides a useful reference point for explaining model trade-offs.

---

## 7. Evaluation Metrics

Each model is evaluated on both the **validation** and **test** sets using:

- Accuracy  
- Weighted F1-score  
- Macro F1-score  
- ROC-AUC (one-vs-rest)  
- Confusion matrix visualization  

The evaluation routine computes predictions, aligns probabilities to class indices, and generates a labeled confusion matrix.

    metrics_rf_val = evaluate_and_report(best_rf_pipeline, X_val, y_val)
    metrics_rf_test = evaluate_and_report(best_rf_pipeline, X_test, y_test)

The tuned Random Forest achieves:

- **Extremely high accuracy** across both validation and test sets  
- **Balanced performance across attack types**  
- **Perfect or near-perfect ROC-AUC values**  

The consistency across validation and test suggests the model generalizes well.

---

## 8. Exporting Model Artifacts

The following items are saved for later inference, Elasticsearch ingestion, and dashboard analytics:

- **best_rf_pipeline.pkl** — tuned Random Forest model  
- **lr_pipeline.pkl** — baseline classifier  
- **project_artifacts.pkl** containing:
  - feature names  
  - test set splits  
  - label encoder  
  - class mapping  

    with open("best_rf_pipeline.pkl", "wb") as f:
        pickle.dump(best_rf_pipeline, f)

These serialized artifacts support downstream integration without retraining.

---

## 9. Summary of the Modeling Approach

The model development workflow emphasizes reliability, balanced evaluation, and reproducibility:

- Stratified sampling maintains consistent class presence  
- SMOTE addresses residual imbalance effectively  
- Randomized search finds performant tree configurations without overfitting  
- Validation and test sets confirm model stability  
- Exported artifacts enable seamless deployment into the Elasticsearch pipeline  

This stage produces a strong, deployable multiclass classifier suitable for real-time SOC environments.
