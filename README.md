# Ford_Car_prediction
'Predicting the car sales by models'
# 🚗 Ford Used Car Price Prediction

A machine learning project that predicts the resale value of used Ford vehicles based on specifications, mileage, age, and engine characteristics.

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)

---

## 📌 Overview

Pricing used vehicles accurately is challenging due to non-linear depreciation, trim variations, and regional market factors. This repository builds an end-to-end regression pipeline—from exploratory data analysis (EDA) and feature engineering to model benchmarking and deployment—to estimate fair market prices for Ford cars.

---

## 📊 Dataset

The model is trained on the **Ford Used Car Dataset** (commonly sourced from Kaggle / UK used car listings), containing **~17,965 records** across **9 features**:

| Feature | Type | Description |
| :--- | :--- | :--- |
| `model` | Categorical | Ford model name (e.g., Fiesta, Focus, Kuga, Mustang) |
| `year` | Numerical | Registration year |
| `price` | Numerical | **Target variable** — listing price (in £ / $) |
| `transmission` | Categorical | Gearbox type (`Manual`, `Automatic`, `Semi-Auto`) |
| `mileage` | Numerical | Total distance driven |
| `fuelType` | Categorical | Fuel source (`Petrol`, `Diesel`, `Hybrid`, `Electric`) |
| `tax` | Numerical | Annual road tax |
| `mpg` | Numerical | Fuel efficiency (miles per gallon) |
| `engineSize` | Numerical | Engine displacement in liters |

---

## 🛠️ Project Structure

```text
ford-car-price-prediction/
│
├── data/
│   ├── raw/                  # Original dataset (ford.csv)
│   └── processed/            # Cleaned and feature-engineered data
│
├── notebooks/
│   ├── 01_eda.ipynb          # Exploratory Data Analysis & visualizations
│   └── 02_modeling.ipynb     # Feature engineering, training & tuning
│
├── src/
│   ├── preprocess.py         # Data cleaning & encoding pipeline
│   ├── train.py              # Model training & serialization
│   └── predict.py            # Inference script for new inputs
│
├── models/
│   └── best_model.pkl        # Saved best-performing regressor
│
├── app.py                    # Streamlit / Flask web app (optional)
├── requirements.txt          # Python dependencies
└── README.md
