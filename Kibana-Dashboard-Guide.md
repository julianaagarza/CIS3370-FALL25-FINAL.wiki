# Kibana Dashboard Guide

This page describes the Kibana dashboard created for the Unified Network Threat Detection System.  
It is designed to give analysts real-time visibility into model predictions, attack trends, and high-confidence alerts.  
The dashboard focuses on operational awareness rather than engineering details, making it suitable for SOC-style monitoring.

## Purpose of the Dashboard
The Kibana dashboard provides an interface for reviewing:
- Live or simulated network flow predictions
- Distribution of predicted attack types
- Confidence levels for each prediction
- Malicious activity trends over time
- High-priority alerts for analyst triage
- Source and destination IP patterns

All data is pulled directly from the `ids-traffic-live` index created by the Python ingestion script.

## Index Pattern Used
The dashboard uses the following index pattern:

`ids-traffic-live*`

The `timestamp` field serves as the time filter for all time-based visualizations.

Common fields used in the dashboard:
- `prediction_label`
- `confidence`
- `is_malicious`
- `src_ip`
- `dst_ip`
- `dst_port`

## Dashboard Layout Overview
The dashboard is organized into four functional areas:

1. **Overview Metrics (Top Row)**
2. **Threat Distributions**
3. **Activity Over Time**
4. **Investigation & Alerting Tools**

This layout allows an analyst to move from broad awareness → trend identification → targeted investigation.

---

## 1. Overview Metrics
At the top of the dashboard, we include a series of summary indicators:

- **Total Network Flows Ingested**
- **Total Malicious Events Detected**
- **Average Confidence Score**
- **Most Frequent Attack Type (Last 5 Minutes)**

These are implemented with Kibana Metric visualizations.  
They provide a quick situational snapshot immediately after loading the dashboard.

---

## 2. Attack Type Distribution
A bar or donut chart displaying the proportion of each predicted label.  
Classes shown include:

- Benign  
- FTP-BruteForce  
- DoS  
- DDoS  
- Web Attacks  
- Infiltration  
- Botnet  

This visualization helps analysts understand what the model is detecting most often.

---

## 3. Malicious vs. Benign Over Time
An area chart that maps benign and malicious predictions over the selected time window.  
It highlights:

- Spikes in malicious activity  
- Periods of high attack intensity  
- Traffic anomalies or sudden shifts  

This graph is aligned using the `timestamp` field so analysts can correlate events chronologically.

---

## 4. Confidence Score Trend
A line chart showing how model confidence changes over time.  
This is useful for detecting:

- Data drift  
- Unusual traffic patterns  
- Potential model degradation  

Sharp drops in confidence can indicate new behavior that differs from training data.

---

## 5. Top Malicious Source IPs
A data table listing source IPs associated with malicious predictions.  
Columns include:

- `src_ip`
- Count of malicious flows
- Most common attack type for that IP

This helps identify recurring offenders that may require deeper investigation.

---

## 6. High-Confidence Alerts Table
A filtered table displaying only high-risk events:

`is_malicious = 1 AND confidence >= 0.95`

Each row shows:
- Timestamp  
- Source IP  
- Destination IP  
- Prediction Label  
- Confidence Score  

This functions as an analyst alert queue for quick triage.

---

## 7. Embedded Raw Log View (Discover Panel)
A Discover search is embedded into the dashboard for raw event inspection.  
This allows analysts to:

- Inspect full JSON documents  
- Apply field filters interactively  
- Confirm accuracy of predictions  
- Validate fields arriving from the ingestion script  

This is especially useful for drilling into a specific IP or attack type.

---

## How Analysts Use the Dashboard
A typical workflow includes:
1. Reviewing summary metrics to understand current activity.
2. Checking the Attack Type Distribution for significant shifts.
3. Examining the Over-Time chart for spikes or waves of attacks.
4. Reviewing the Confidence Trend to ensure model stability.
5. Investigating high-risk IPs from the Top Malicious Sources table.
6. Triage alerts in the High-Confidence table.
7. Opening the Discover log to inspect raw flow records.

This structure balances clarity and depth, supporting both quick reviews and detailed analysis.

---

## Why This Dashboard Works Well
- Organized around real SOC workflows  
- Provides immediate insights without overwhelming detail  
- Focuses only on fields the model and ingestion script actually produce  
- Supports both real-time monitoring and retrospective analysis  
- Fully synchronized with the Elasticsearch ingestion pipeline  

The result is a dashboard that feels cohesive, clean, and purpose-built for this IDS project.
