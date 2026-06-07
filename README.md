# 🏭 Predictive Maintenance for Industrial IoT

## 📌 Project Overview
Unplanned equipment downtime costs industrial sectors millions of dollars annually. This project demonstrates an end-to-end data data pipeline and Machine Learning model designed to predict machine failures before they occur, enabling proactive maintenance strategies.

## 🛠️ Technology Stack
* **Cloud Data Warehouse:** Google BigQuery
* **Data Querying & Transformation:** SQL
* **Programming Language:** Python
* **Machine Learning:** Scikit-Learn (Random Forest)
* **Data Manipulation:** Pandas, NumPy

## 🧠 The Physics-Driven Approach (Feature Engineering)
Rather than treating the dataset purely as numbers, this project applies physical and thermodynamic principles to extract meaningful features. Using SQL on BigQuery, I engineered a new critical feature:
* **`thermal_stress_diff`**: Calculated as `(Process temperature - Air temperature)`. This metric acts as a direct physical indicator of thermal fatigue on the machinery, significantly improving the model's predictive capability.

<img width="1437" height="724" alt="sql_feature_engineering" src="https://github.com/user-attachments/assets/d58f7008-14dc-4a59-a632-b13ec6444610" />


## 🚀 Machine Learning Pipeline
The processed data was extracted and fed into a Python environment to build a robust classification model. 
* **Algorithm:** Random Forest Classifier
* **Target Variable:** `Machine failure` (Binary: 0 for healthy, 1 for failure risk)
* **Test Size:** 20% of the industrial dataset.

<img width="1440" height="808" alt="model_training" src="https://github.com/user-attachments/assets/fd25bda2-8915-4257-a87f-1ce557cd7064" />


## 📊 Results & Business Impact
The model achieved an exceptional predictive performance, proving its reliability for real-world industrial deployment:
* **Accuracy Score:** **98.60%**
* **Impact:** Deploying this model allows facility managers to shift from reactive repairs to predictive interventions, maximizing equipment lifespan and operational efficiency.

<img width="1438" height="815" alt="model_results" src="https://github.com/user-attachments/assets/ff721509-1603-4275-a9af-fc0dcad3c553" />

---
*Developed as a demonstration of applying analytical physics and advanced data science to industrial challenges.*
