# 🚖 New York City Taxi Trip Duration Prediction

Predicting taxi trip duration using Machine Learning models with feature engineering and LightGBM.

---

## 📌 Project Overview

This project focuses on predicting taxi trip duration in New York City using historical trip data.

It includes:
- Data cleaning & preprocessing
- Feature engineering (time + geo features)
- Model building (Decision Tree, Random Forest, LightGBM)
- Hyperparameter tuning
- Kaggle evaluation

---

## 📊 Dataset

- Source: Kaggle NYC Taxi Trip Duration
- link: https://www.kaggle.com/competitions/nyc-taxi-trip-duration/data
- Rows: ~1.45 million
- Features:
  - Pickup & dropoff coordinates
  - Datetime features
  - Passenger count
  - Trip duration (target)

---

## ⚙️ Feature Engineering

### 🕒 Time Features
- Hour
- Month
- Peak Hour
- Weekend
- Time Period (Morning, Afternoon, etc.)

### 🌍 Geo Features
- Haversine Distance
- Latitude Difference
- Longitude Difference

### 🚦 Data Cleaning
- Removed outliers (duration, speed, distance)
- Filtered invalid passenger counts

---

## 🤖 Models Used

- Decision Tree Regressor
- Random Forest Regressor
- LightGBM Regressor (Best)

---

## 📈 Model Performance

| Model          | R² Score |
|----------------|----------|
| Decision Tree  | ~0.68    |
| Random Forest  | ~0.69    |
| LightGBM       | ~0.75+   |

---

## 🏆 Kaggle Result

![Kaggle Score](./images/screenshot.png)

- Public Score: ~0.45

---

## 🛠️ Tech Stack

- Python
- Pandas, NumPy
- Scikit-learn
- LightGBM

---

## 📂 Project Structure
📁 project/
│
├── notebook.ipynb
├── screenshot.png
├── README.md


---

## 🚀 How to Run

```bash
pip install pandas numpy scikit-learn lightgbm

## run notebook
jupyter notebook