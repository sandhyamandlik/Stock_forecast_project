# TIME SERIES STOCK FORECASTING

A stock price prediction project using ARIMA, SARIMA, Prophet, and LSTM models.  
Built with an interactive Streamlit web application for comparing forecasts.

---

# PROJECT OVERVIEW

This project predicts future stock prices using:

• ARIMA  
• SARIMA  
• Prophet  
• LSTM (Deep Learning)

Users can:
- Select stock symbol
- Choose date range
- Compare different forecasting models
- Visualize trends and predictions

---

# PROJECT STRUCTURE

```
Stock_forecast_project/
│
├── data/
├── models/
├── notebooks/
├── app.py
├── requirements.txt
└── README.md
```

---

# DATA COLLECTION

- Data Source: Yahoo Finance
- Library Used: `yfinance`
- Fetches historical stock price data

---

# EXPLORATORY DATA ANALYSIS

- Time series visualization
- Trend & seasonality analysis
- Decomposition
- Stationarity check (ADF Test)

---

# 🤖 FORECASTING MODELS

## 🔹 ARIMA
Statistical model for linear trend forecasting.

## 🔹 SARIMA
Handles seasonality in time series data.

## 🔹 Prophet
Developed by Meta (Facebook) for trend and seasonality detection.

## 🔹 LSTM
Deep learning model using TensorFlow for sequence prediction.

---

# MODEL EVALUATION

Models are compared using:

- MAE
- RMSE
- MAPE

---

# STREAMLIT APPLICATION

Interactive web app where users can:

- Enter stock ticker (AAPL, TSLA, INFY, etc.)
- Select forecasting model
- Choose prediction period
- View forecast graph

---

# ⚙️ HOW TO RUN LOCALLY

## 1️⃣ Clone Repository

```bash
git clone https://github.com/sandhyamandlik/Stock_forecast_project.git
cd Stock_forecast_project
```

## 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

## 3️⃣ Run Streamlit App

```bash
streamlit run app.py
```

---

# 🛠 TECHNOLOGIES USED

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- Prophet
- TensorFlow
- Streamlit
- yfinance

---

# 🎯 PROJECT OBJECTIVES

- Apply time series forecasting techniques
- Compare statistical and deep learning models
- Build a user-friendly forecasting tool

---

# FUTURE IMPROVEMENTS

- Multivariate forecasting
- Cloud deployment
- Real-time data integration
- Sentiment analysis integration

---


Add your screenshot here:

```
![App Screenshot](screenshot.png)
```

---

⭐ If you like this project, consider giving it a star!
