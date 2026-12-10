# Retail Sales Forecasting

This project explores historical retail sales and builds a short-horizon time-series forecast.

## Notebooks
- [Original notebook](Retailed%20Demand%20Forecasting%20Using%20ML.ipynb): initial sales analysis and forecasting experiments.
- [Improved evaluation notebook](Retail_Sales_ARIMA_Evaluation.ipynb): chronological 30-day holdout, naive and weekly seasonal-naive baselines, ARIMA comparison, MAE/RMSE/MAPE, and a 30-day future forecast.

## Dataset
The improved notebook downloads the `rohitsahoo/sales-forecasting` dataset through KaggleHub and reads `train.csv`. It expects `Order Date` and `Sales`, aggregates order rows into daily total sales, and fills missing calendar dates with zero. This is not a store-item panel forecast.

## Run
Open the improved notebook in Jupyter or Colab. Install the listed dependencies and configure Kaggle access if the KaggleHub dataset requires it.

## Limitations
Filling missing dates with zero assumes no recorded order means zero sales. A single holdout is a basic benchmark; rolling-origin validation and store/item-level models would strengthen the analysis. Metrics are generated at runtime and are not hard-coded.
