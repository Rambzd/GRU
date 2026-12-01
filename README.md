# Deep Sequence Forecasting with Gated Recurrent Units (GRU)

[![Python](https://img.shields.io/badge/Python-Deep%20Learning%20%2F%20GRU-0F2C59?style=flat-square)](#)
[![License](https://img.shields.io/badge/License-MIT-059669?style=flat-square)](LICENSE)

End-to-end time-series sequence modeling pipeline using **Gated Recurrent Units (GRU)** evaluated on historical **`NVDA`** and **`AAPL`** market time-series datasets (`GRU_Main.ipynb`, `GRU_Test.ipynb`).

![GRU NVDA Forecast](assets/gru_nvda_forecast.png)

## Engineering Pipeline
1. **Data Ingestion & Normalization:** Sliding-window sequence construction and min-max scaling over multi-year `NVDA.csv` and `AAPL.csv` time series.
2. **GRU Architecture:** Stacked Gated Recurrent Unit layers with dropout regularization to capture temporal dependencies while mitigating vanishing gradients.
3. **Out-of-Sample Evaluation:** Quantitative RMSE/MAE validation and trajectory visualization on held-out test windows.
