# 🏦 Bay Street: Real-Time Financial Fraud Detection System

**Project Type:** End-to-End Data Engineering & MLOps  
**Target Audience:** Canadian Financial Institutions (RBC, TD, Scotiabank, CIBC, BMO)  
**Core Competency:** Medallion Architecture, Real-time Streaming, Handling Class Imbalance

---

## 🚀 Project Overview
In the Canadian banking sector, financial institutions process billions of transactions daily. Under **OSFI B-10** regulatory guidelines, these banks are required to maintain high-integrity, auditable systems to manage operational risks like fraud.

**Bay Street** is a production-grade fraud detection engine built on the **Databricks Lakehouse**. It leverages a **Medallion Architecture** to transform raw transaction streams into actionable intelligence, using **XGBoost** to identify fraudulent patterns with a **0.998 AUPRC**.

---

## 🏗️ Technical Architecture
This system follows the industry-standard **Medallion Design Pattern** to ensure data quality and lineage:

### 🥉 Bronze Layer (Raw Ingestion)
* **Technology:** Databricks AutoLoader (`cloudFiles`)
* **Process:** Ingested synthetic financial transaction data (PaySim) directly from Cloud Volumes.
* **Key Feature:** Implemented **Schema Evolution** to ensure pipeline stability against upstream data changes.

### 🥈 Silver Layer (Transformation & Enrichment)
* **Technology:** PySpark Structured Streaming
* **Process:** Performed data cleaning, type enforcement, and deduplication.
* **Feature Engineering:** Developed custom features such as `balance_ratio` (transaction magnitude relative to account balance) to enhance model predictive power.

### 🥇 Gold Layer (ML Ops & Intelligence)
* **Technology:** XGBoost, MLflow, Databricks Dashboards
* **Process:** Conducted targeted **under-sampling** to address extreme class imbalance (<0.1% fraud cases).
* **Tracking:** Utilized **MLflow** for experiment tracking, parameter logging, and model versioning.

---

## 🧪 Machine Learning Performance
Fraud detection is a "needle in a haystack" problem. Standard accuracy (99.9%) is often a "useless" metric because it ignores the rare fraud cases.

* **Primary Metric:** Area Under Precision-Recall Curve (**AUPRC**)
* **Result:** **0.998 AUPRC**
* **Significance:** High AUPRC indicates the model effectively captures true fraud (Recall) while maintaining a low false-positive rate (Precision), saving the bank operational costs in manual investigations.

---

## 📊 Business Intelligence & Visualization
I developed a **Databricks AI/BI Dashboard** to provide a "command center" for fraud analysts:
* **Real-Time Risk Alerts:** Lists transactions with >80% fraud probability for immediate review.
* **Capital Exposure:** Visualizes the dollar amount currently at risk by transaction type (e.g., Transfer vs. Cash Out).
* **Operational Monitoring:** Tracks model performance and transaction volume trends.

---

## 🛠️ Tech Stack
| Category | Technology |
| :--- | :--- |
| **Platform** | Databricks (Serverless Compute, Unity Catalog) |
| **Storage** | Delta Lake |
| **Processing** | PySpark (Streaming & SQL) |
| **ML/AI** | XGBoost, Scikit-learn, MLflow |
| **DevOps** | GitHub Integration (Databricks Git Folders) |

---

## 💡 Technical Challenges Overcome
* **Unrelated Histories:** Resolved complex Git version control issues between local notebooks and cloud-native Git Folders.
* **Data Integrity:** Handled `_rescued_data` column conflicts during Spark-to-Pandas conversions for model training.
* **Cost Optimization:** Utilized `trigger(availableNow=True)` to balance the power of streaming logic with the cost-efficiency of batch processing.

---

## 🚀 How to Use
1. **Clone:** Clone this repo into your Databricks workspace using Git Folders.
2. **Data:** Upload the PaySim CSV to a Unity Catalog Volume.
3. **Execute:** Run notebooks `01_Bronze`, `02_Silver`, and `03_Gold` in order.

---
