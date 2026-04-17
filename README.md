\# 🚨 Anomaly Detection in Sensor Data



\## 📌 Problem Statement



In modern energy manufacturing plants, continuous monitoring of equipment through sensor data is critical for ensuring operational efficiency and safety. Detecting anomalies in such systems is challenging due to high-volume time-series data and the rarity of abnormal events.



The objective of this project is to build a machine learning model that can accurately identify anomalous behavior from sensor readings. The dataset contains multiple sensor measurements along with timestamps and a binary target indicating normal or anomalous operation.



A major challenge is \*\*severe class imbalance\*\*, where anomalies represent a very small fraction of the data. The goal is to develop a robust system that detects rare anomalies while minimizing false alarms.



\---



\## 📊 Data Overview



The dataset is provided in Parquet format:



\* `train.parquet` → Training dataset

\* `test.parquet` → Test dataset

\* `submission.parquet` → Final predictions



\### Features:



\* \*\*Date\*\* → Timestamp of observation

\* \*\*X1 – X5\*\* → Sensor readings

\* \*\*target\*\* → Anomaly indicator (1 = anomaly, 0 = normal)



\---



\## 🔄 Workflow



The project follows a structured machine learning pipeline:



1\. \*\*Exploratory Data Analysis (EDA)\*\*



&#x20;  \* Identified severe class imbalance (\~0.86% anomalies)

&#x20;  \* Analyzed feature distributions and correlations



2\. \*\*Feature Engineering\*\*



&#x20;  \* Time-based features: hour, day, month

&#x20;  \* Statistical features: rolling mean, rolling standard deviation

&#x20;  \* Z-score for anomaly sensitivity



3\. \*\*Model Building\*\*



&#x20;  \* Logistic Regression

&#x20;  \* Random Forest

&#x20;  \* XGBoost



4\. \*\*Evaluation Metrics\*\*



&#x20;  \* Precision

&#x20;  \* Recall

&#x20;  \* F1-score (primary focus due to imbalance)



5\. \*\*Cross-Validation\*\*



&#x20;  \* Ensured model stability and generalization



6\. \*\*Final Prediction\*\*



&#x20;  \* Generated predictions on test data

&#x20;  \* Created submission file



\---



\## 🧠 Models \& Performance



\* Logistic Regression struggled with class imbalance

\* Tree-based models performed significantly better

\* \*\*Random Forest\*\* achieved the best anomaly detection performance

\* \*\*XGBoost\*\* provided stable and consistent results



\---



\## 📈 Key Insights



\* Severe class imbalance requires careful metric selection

\* Feature engineering played a critical role in performance

\* Temporal and rolling statistical features improved anomaly detection

\* Ensemble models are highly effective for this type of problem



\---



\## 🛠️ Technologies Used



\* Python

\* Pandas, NumPy

\* Scikit-learn

\* XGBoost

\* Matplotlib / Seaborn



\---



\## ▶️ How to Run



1\. Clone the repository

2\. Open `anomaly\_detection.ipynb`

3\. Run all cells



\---



\## 📌 Conclusion



This project demonstrates that combining \*\*feature engineering with ensemble models\*\* provides a strong baseline for anomaly detection in industrial sensor data.



Random Forest and XGBoost effectively handled class imbalance and improved detection of rare events. The approach can be further extended using deep learning models such as Autoencoders or LSTMs.



\---



\## 🚀 Future Improvements



\* Deep learning models (Autoencoders, LSTM)

\* Hyperparameter tuning

\* Real-time anomaly detection system

\* Deployment using Streamlit



\---



\## 👤 Author



\*\*Soumya Ranjan\*\*



