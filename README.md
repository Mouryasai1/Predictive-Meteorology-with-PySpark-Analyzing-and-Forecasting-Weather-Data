# 🌦️ Predictive Meteorology with PySpark — Weather Forecasting

> **Published Research** — International Conference on Informatics (ICI-2023) | August 2023

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python)
![PySpark](https://img.shields.io/badge/PySpark-3.x-orange?logo=apachespark)
![Hadoop](https://img.shields.io/badge/Hadoop-HDFS-yellow?logo=apachehadoop)
![Tableau](https://img.shields.io/badge/Tableau-Dashboard-blue?logo=tableau)
![Status](https://img.shields.io/badge/Status-Published-green)

---

## 📌 Overview

A distributed big data pipeline built with **Apache PySpark** to analyse large-scale weather datasets from the **NCEI (National Centers for Environmental Information)** Global Surface Summary database. The project applies statistical analysis and time-series forecasting to predict station-level temperature trends across multiple weather stations.

This work was presented and published at the **International Conference on Informatics (ICI-2023)**.

---

## 🎯 Key Results

| Metric | Result |
|--------|--------|
| Dataset Size | 1M+ weather records processed |
| Forecasting Method | ARIMA Time-Series Model |
| Platforms Used | MapReduce + Apache Spark |
| Publication | ICI-2023 (International Conference on Informatics) |

---

## 🛠️ Tech Stack

| Category | Tools |
|----------|-------|
| **Big Data Processing** | Apache PySpark, Hadoop (HDFS, MapReduce) |
| **Language** | Python 3.8+ |
| **Time-Series Forecasting** | ARIMA Model |
| **Statistical Analysis** | PySpark MLlib, Pandas, NumPy |
| **Visualisation** | Matplotlib |
| **Environment** | Jupyter Notebook |

---

## 📊 What This Project Does

1. **Data Ingestion** — Loads large-scale NCEI weather CSV datasets into PySpark DataFrames
2. **Data Cleaning** — Removes missing/invalid temperature readings and standardises formats
3. **Statistical Analysis** — Computes maximum, minimum, and average temperatures per station
4. **Comparative Analysis** — Benchmarks MapReduce vs Spark performance on identical tasks
5. **Time-Series Forecasting** — Applies ARIMA model to predict future station-level temperatures
6. **Visualisation** — Interactive Tableau dashboard with dynamic filters for station and date range

---

## 📁 Project Structure

```
weather-forecasting-pyspark/
│
├── data/
│   └── ncei_weather_sample.csv       # Sample dataset (full data from NCEI)
│
├── notebooks/
│   ├── 01_data_ingestion.ipynb       # Data loading and cleaning
│   ├── 02_statistical_analysis.ipynb # Temperature metrics computation
│   ├── 03_arima_forecasting.ipynb    # Time-series forecasting
│   └── 04_visualisation.ipynb        # Charts and insights
│
├── src/
│   ├── data_pipeline.py              # PySpark ETL pipeline
│   ├── statistical_analysis.py       # Metric computation functions
│   └── forecasting.py                # ARIMA model implementation
│
├── requirements.txt
└── README.md
```

---

## 🚀 How to Run

### Prerequisites
```bash
pip install pyspark pandas numpy matplotlib statsmodels
```

### Run the Pipeline
```bash
# Start with data ingestion
jupyter notebook notebooks/01_data_ingestion.ipynb

# Run statistical analysis
jupyter notebook notebooks/02_statistical_analysis.ipynb

# Run ARIMA forecasting
jupyter notebook notebooks/03_arima_forecasting.ipynb
```

### Or run directly
```bash
spark-submit src/data_pipeline.py
```

---

## 📈 Sample Output

```
Station Analysis Results:
─────────────────────────────────────────────
Max Temperature Station:   USW00094728 → 42.3°C
Min Temperature Station:   USW00026411 → -38.7°C
Average Temperature:       18.6°C across all stations
Records Processed:         1,000,000+
─────────────────────────────────────────────
ARIMA Forecast (Next 30 days):
  Station USW00094728: 38.2°C → 35.1°C (trending down)
```

---

## 📜 Publication

**Title:** Predictive Meteorology with PySpark: Analyzing and Forecasting Weather Data

**Conference:** International Conference on Informatics (ICI-2023)

**Published:** August 2023

---

## 👤 Author

**Kona Mourya Sai Chandra**
- 📧 k.mourya77@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/Msc2003)
- 🐙 [GitHub](https://github.com/Mouryasai1)
