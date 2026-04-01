# 🌦️ Weather Forecasting using Feedforward Neural Network

This project uses a Feedforward Neural Network (FNN) built with PyTorch to predict weather data based on Australian meteorological features.

## 📊 Dataset

* Source: weatherAUS dataset

* Features used:

  * MinTemp, Rainfall, WindSpeed9am, WindSpeed3pm
  * Humidity9am, Humidity3pm
  * Pressure9am, Pressure3pm
  * Temp9am

* Target: **MaxTemp**

## 🧠 Model

* Feedforward Neural Network (PyTorch)
* Hidden layers with ReLU activation
* Optimized using Adam and MSE loss

## 📈 Results

* MAE: ~1.21
* RMSE: ~2.5
* R²: ~0.94

## ⚖️ Fairness Analysis

The model was evaluated across temperature groups and showed slightly better performance on higher temperature ranges.

## 🚀 How to Run

```bash
pip install -r requirements.txt
```

Then open the notebook and run all cells.

## 👤 Author

Rithik Vishal Nair
Master of Applied Artificial Intelligence, Deakin University

