# Elasticsearch Integration Pipeline

## 1. Architecture Overview
The system utilizes a custom **Python Ingestion Script** (Data Shipper) rather than a traditional Logstash pipeline. This decision was made to allow for real-time model inference *before* indexing. The script acts as a bridge between the raw network data and the visualization engine.

### Data Flow Diagram
```mermaid
sequenceDiagram
    participant Python as Inference Script
    participant Model as Random Forest (.pkl)
    participant ES as Elasticsearch
    participant Kibana as Kibana

    Python->>Model: 1. Input Flow Features
    Model-->>Python: 2. Return Prediction (Label + Confidence)
    Python->>Python: 3. Construct JSON Document
    Python->>ES: 4. POST /ids-traffic-live/_doc
    ES-->>Python: 5. 201 Created (ACK)
    Kibana->>ES: 6. GET /ids-traffic-live/_search
```
---

* Design Decision: Python Shipper vs. Logstash 
We chose a custom Python script over Logstash because we need to run complex Machine Learning inference (model.predict_proba) on the data in real-time. Logstash is great for parsing text, but Python is required to deserialize the scikit-learn model and calculate confidence scores dynamically for our simulation.

---

## 2. The Ingestion Script (export_to_elasticsearch.py)

The ingestion script is the engine of the live simulation. It performs the following operations for every single network flow:

1. Feature Alignment: Ensures the input data columns match the exact 78 features expected by the trained model.
2. Inference:
* Loads the trained best_rf_pipeline.pkl.
* Predicts the class (e.g., Benign, FTP-BruteForce).
* Calculates the Confidence Score (probability estimate).
3. Tagging: Adds metadata such as is_malicious (0 or 1) to simplify Kibana filtering.
4. Indexing: Uses the elasticsearch Python client to push the document to the ids-traffic-live index.

## 3. JSON Data Schema

```text
{
  "timestamp": "2025-12-08T14:30:00Z",
  "src_ip": "192.168.1.105",
  "dst_ip": "10.0.2.15",
  "dst_port": 21,
  "protocol": 6,
  "flow_duration": 1500,
  "packet_count": 45,
  "prediction_label": "FTP-BruteForce",
  "confidence": 0.998,
  "is_malicious": 1
}

# Key Field Descriptions
* timestamp: the time of ingestion
* prediction_label: The specific class predicted by the Random Forest model (e.g Benign, DoS-Hulk, etc)
* confidence: a float between 0.0 and 1.0 indicating how certain the model is.
* is_malicious: a binary flag, (0 = safe, 1 = threat)

---

## 4. Index Mapping and Settings

While ElasticSearch can dynamically guess field types, we enforce specific mappings to ensure accurate readings in Kibana.

---

## 5. Usage and Execution

To start the ingestion pipeline and simulate live traffic:

1. Ensure Elasticsearch is running locally on port 9200.
2. Navigate to the project folder and run the script.
3. Verify data is loading by: curl -X GET "localhost:9200/_cat/indices?v", or look for ids-traffic-live output in Kibana.

