# Microsoft Stock Price Forecasting using LSTM and Hybrid LSTM-ARIMA

This repository contains the implementation of my undergraduate thesis on
Microsoft Corporation (MSFT) stock price forecasting using multivariate
Long Short-Term Memory (LSTM) and Hybrid LSTM-ARIMA models.

## Research Overview

The study compares the forecasting performance of:

- Multivariate LSTM
- Hybrid LSTM-ARIMA

The hybrid model incorporates ARIMA residuals as an additional input feature
to the LSTM model, allowing the model to utilize information that is not fully
captured by the linear ARIMA component.

Historical Microsoft (MSFT) stock data from 2008 to 2025 were obtained from
Yahoo Finance.

## Features

The models use historical market data and technical indicators, including:

- Open
- High
- Low
- Close
- Volume
- EMA 50
- EMA 100
- EMA 150
- MACD Line
- Signal Line
- MACD Histogram
- RSI 14
- ATR 14
- ARIMA Residual (Hybrid model)

## Methodology

The general workflow consists of:

1. Data collection
2. Technical indicator calculation
3. Chronological train-validation-test splitting
4. Data normalization using Min-Max Scaling
5. Sliding window generation
6. ARIMA modeling and residual generation
7. LSTM and Hybrid LSTM-ARIMA training
8. Hyperparameter tuning
9. Model evaluation
10. Permutation Feature Importance (PFI) analysis

Four chronological data split scenarios were evaluated:

| Scenario | Train | Validation | Test |
|---|---:|---:|---:|
| 1 | 80% | 10% | 10% |
| 2 | 64% | 16% | 20% |
| 3 | 70% | 20% | 10% |
| 4 | 70% | 15% | 15% |

## Evaluation Metrics

Model performance was evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)
- R² Score

## Best Results

### LSTM

The best LSTM model was obtained using the 70:15:15 data split.

| Metric | Result |
|---|---:|
| MAE | 9.337 |
| RMSE | 11.904 |
| MAPE | 2.216% |
| R² | 0.962 |

### Hybrid LSTM-ARIMA

The best Hybrid LSTM-ARIMA model was obtained using the 70:20:10 data split.

| Metric | Result |
|---|---:|
| MAE | 9.496 |
| RMSE | 11.682 |
| MAPE | 2.099% |
| R² | 0.928 |

The results show that neither model dominates across all evaluation metrics.
The LSTM model achieved better MAE and R², while the Hybrid LSTM-ARIMA
model achieved better RMSE and MAPE.

## Feature Importance

Permutation Feature Importance (PFI) was used to analyze the contribution of
each input variable.

Historical price variables, particularly:

- Close
- High
- Open
- Low

were found to be among the most influential features for MSFT stock price
forecasting.

## Repository Files

- `801010lstm (1).ipynb`  
  LSTM modeling experiment.

- `hybrid-641620-asli.ipynb`  
  Hybrid LSTM-ARIMA modeling experiment.

## Technologies

- Python
- Pandas
- NumPy
- TensorFlow / Keras
- Statsmodels
- Scikit-learn
- Matplotlib

## Thesis

**Title:**  
*Analisis Perbandingan Kinerja Model Hybrid LSTM-ARIMA dan LSTM dalam
Memprediksi Harga Saham Microsoft Corporation (MSFT) dengan Indikator
Teknikal*

Undergraduate Thesis  
Data Science Technology  
Universitas Airlangga, 2026
