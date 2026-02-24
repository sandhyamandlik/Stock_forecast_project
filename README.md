Time Series Stock Forecasting

A complete stock price forecasting project using multiple time series models including ARIMA, SARIMA, Prophet, and LSTM.

This project was developed as part of a Data Analytics Internship to demonstrate real-world forecasting techniques on historical stock market data.

Project Overview

This project predicts future stock prices using both:

📊 Statistical Models (ARIMA, SARIMA)

🤖 Machine Learning & Deep Learning Models (Prophet, LSTM)

An interactive Streamlit web application allows users to:

Select stock symbols

Choose date ranges

Compare forecasting models

Visualize historical trends and predictions

🗂 Project Structure
1️⃣ Data Collection

Historical stock data fetched using Yahoo Finance API (yfinance)

Adjustable time range selection

2️⃣ Exploratory Data Analysis (EDA)

Time series visualization

Trend and seasonality analysis

Time series decomposition

Stationarity checks (ADF Test)

3️⃣ Forecasting Models
🔹 ARIMA

Captures linear trends

Suitable for stationary time series

🔹 SARIMA

Handles seasonality in stock data

Extension of ARIMA

🔹 Prophet

Developed by Facebook

Handles seasonality and trend shifts effectively

Easy and robust forecasting

🔹 LSTM (Long Short-Term Memory)

Deep learning model using TensorFlow

Captures long-term dependencies

Suitable for sequential time series data

📊 Evaluation Metrics

Models are compared using:

MAE – Mean Absolute Error

RMSE – Root Mean Squared Error

MAPE – Mean Absolute Percentage Error

These metrics help evaluate prediction accuracy.

💻 Streamlit Web Application

The interactive app allows users to:

Enter stock ticker (e.g., AAPL, TSLA, INFY)

Select forecasting model

Choose prediction period

Visualize comparison between actual and predicted prices

To run the app locally:

git clone https://github.com/sandhyamandlik/Stock_forecast_project.git
cd Stock_forecast_project
pip install -r requirements.txt
streamlit run app.py
🛠 Tools & Libraries Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Statsmodels (ARIMA, SARIMA)

Prophet

TensorFlow (LSTM)

Streamlit

yfinance

🎯 Project Goals

Apply different time series models to real stock data

Compare forecasting techniques

Build a user-friendly interactive forecasting tool

Demonstrate practical data analytics skills

🔮 Future Enhancements

Add multivariate time series forecasting

Deploy app on Streamlit Cloud

Integrate real-time stock updates

Add sentiment analysis using news data
