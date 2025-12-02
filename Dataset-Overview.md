# Dataset Overview

This page provides a detailed description of the CICIDS2018 dataset as used in this project. The focus is on the specific CSV files selected, the structure of the data, the types of features included, and the common issues that require preprocessing.

---

## Overview

The CICIDS2018 dataset is a large network intrusion dataset containing labeled traffic flows representing both benign and malicious behavior. Each traffic flow includes dozens of numeric features derived from packet statistics, timing values, and protocol characteristics.

This project uses a subset of CSV files from the dataset corresponding to specific days. These files provide the labeled flows used for training, testing, and evaluating the machine learning model.

---

## Selected Dataset Days

### Training Days

The following days are used to build the training dataset:

- 02-14-2018  
- 02-15-2018  
- 02-16-2018  
- 02-21-2018  
- 02-22-2018  

### Testing and Evaluation Days

These days are used for evaluation and final testing:

- 02-28-2018  
- 03-01-2018  
- 03-02-2018  

Each file contains thousands of labeled flows that represent a mixture of benign traffic and various types of attacks.

---

## Data Contents

Each CICIDS2018 CSV file contains:

- Approximately 80 flow-based numeric features  
- Statistical packet-level summaries  
- Timing and duration measurements  
- Forward and backward packet counts  
- Flag and protocol indicators  
- A label indicating benign or malicious traffic  

The dataset is flow-based, meaning each row corresponds to an individual bidirectional network flow.

The features span categories such as:

- Traffic volume  
- Packet size distributions  
- Timing intervals  
- Flow ratios and rates  
- Protocol-level indicators  
- Flag counters  

These features are fully numeric after preprocessing.

---

## Labels

The label column includes values such as:

- BENIGN  
- DoS Hulk  
- DoS GoldenEye  
- Bot  
- Infiltration  
- SSH-BruteForce  
- HTTPS-based attacks  
- PortScan  

The specific label variety depends on the selected dataset day.  
All labels are encoded into integer categories during preprocessing.

---

## Common Dataset Issues

The raw CICIDS2018 CSV files contain several known inconsistencies that must be addressed before model training.

Common issues include:

- Column names containing spaces or inconsistent casing  
- Numeric columns with stray characters or whitespace  
- Missing values  
- Infinite values caused by division-by-zero issues  
- Columns that contain only zeros  
- Variation in columns between files  

These issues are resolved in the preprocessing workflow covered in the next Wiki page.

---

## File Size Considerations

The selected CSV files can be large, with some days containing hundreds of thousands of flows.  
Running operations across multiple days may require:

- Chunked loading  
- Memory management in Colab  
- Scaling operations that avoid unnecessary copies  

This is addressed in the preprocessing and environment setup procedures.

---

## Summary

The CICIDS2018 dataset provides an extensive set of flow-based features suitable for machine learning based intrusion detection.  
The selected days offer a balanced mix of benign and malicious traffic for training and evaluation.  
Understanding the structure and issues within the dataset is essential before running preprocessing, feature extraction, or modeling.

The next page covers the preprocessing and feature engineering pipeline in detail.

---
