# Connected Vehicle Telematics & Big Data Pipeline

## 📌 Project Overview
This repository contains a cloud-native big data pipeline designed to simulate, process, and analyze real-time telematics streams from a fleet of connected vehicles. The pipeline handles data ingestion, processes high-volume logs using distributed dataframes, flags safety/mechanical anomalies, and stores optimized files in a data lake layer.

### Core Architecture Concept

---

## 🛠️ Tech Stack & Concepts Demonstrated
* **Data Ingestion & Serialization:** Simulated IoT device JSON payloads (Vehicle Telematics).
* **Big Data Engine:** Apache Spark / PySpark DataFrames for distributed computing.
* **Storage Layer:** Delta Lake Tables (ACID transactions, Parquet file optimization).
* **Query Engine:** Databricks Serverless SQL Analytics.
* **Data Visualization:** Operational Fleet Dashboards.
* ### 🤖 Advanced Milestone: Predictive Maintenance AI Engine
- Integrated **PySpark MLlib** directly onto the Delta Lake storage layer to build an end-to-end machine learning pipeline.
- Trained a **Random Forest Regressor** model using distributed computing to analyze patterns across vehicle speed and fuel levels.
- Achieved high accuracy in forecasting real-time `Engine_Temp_C` values, proving capability for predictive maintenance and breakdown prevention.


---

## 🏎️ Implementation Pipeline Steps

<img width="1408" height="768" alt="1002828942" src="https://github.com/user-attachments/assets/b8c3a696-95eb-4a82-bc7b-ee2b7183b327" />
### 1. IoT Telematics Device Simulation
Mocked an automotive edge device tracking core vehicle vitals including **VIN (Vehicle Identification Number)**, vehicle speed ($km/h$), engine temperature ($°C$), and fuel level percentage.


### 2. Distributed Batch Analytics (PySpark)
Scaled the ingestion processing to a multi-vehicle batch array using distributed **Spark DataFrames**. Implemented real-time conditional logic thresholds to flag critical fleet emergencies:
* `Speed_KMH > 130` (Safety Risk)
* `Engine_Temp_C > 100` (Mechanical Failure Risk)

### 3. Delta Lake Storage Integration
Persisted the filtered anomaly alerts to a permanent, optimized storage tier using **Delta Lake syntax**, ensuring structural enforcement and downstream analytics stability.

### 4. Fleet Analytics via SQL
Executed analytical queries against the production lake tables using standard serverless enterprise **SQL**.

---

## 📊 Insights & Visualizations
By tracking fleet telemetry on a scatter chart mapping **Speed** vs **Engine Temperature**, our pipeline isolated a critical structural threat:

* **Identified Vehicle Target:** VIN ending in `999999`
* **Status:** Active Over-speeding hazard (**145 KMH**) combined with severe engine overheating (**105°C**).

---

## 🚀 Future Enhancements (IIoT Architecture Plan)
To scale this into a production multi-cloud framework, the future blueprint includes:
1. Translating physical shop floor PLC tags using **OPC UA**.
2. Stream ingestion over the public internet using lightweight **MQTT via AWS IoT Core**.
3. Serverless compute routing via **AWS Lambda** into **Amazon S3**.
4. Cross-cloud synchronization into **Microsoft Azure** for enterprise Digital Twin mapping.

