# Retail Sales Forecasting

This project explores historical retail sales and builds a short-horizon time-series forecast using ARIMA.

## Notebooks

- [Original notebook](Retailed%20Demand%20Forecasting%20Using%20ML.ipynb): initial sales trend analysis and ARIMA experiments.
- [Improved evaluation notebook](Retail_Sales_ARIMA_Evaluation.ipynb): a chronological 30-day holdout, naive and seasonal-naive baselines, ARIMA comparison, MAE/RMSE/MAPE, and a 30-day future forecast.

## Dataset used by the notebook

The notebook downloads the `rohitsahoo/sales-forecasting` dataset through KaggleHub and reads its `train.csv` file. It uses `Order Date` and `Sales` columns, aggregates order rows to daily total sales, and fills missing calendar dates with zero. This workflow is therefore an order-level daily sales series; it does not currently build separate forecasts for store-item combinations.

## Workflow

1. Download and validate the dataset.
2. Parse order dates and aggregate sales by day.
3. Create a chronological train/test split using the final 30 calendar days.
4. Compare a last-value naive baseline, a seven-day seasonal-naive baseline, and ARIMA(1,1,1).
5. Evaluate on the holdout using MAE, RMSE, and MAPE (excluding zero actual values from MAPE).
6. Refit ARIMA on all available data and forecast the next 30 calendar days.

## Run

Open `Retail_Sales_ARIMA_Evaluation.ipynb` in Jupyter or Google Colab and run the cells in order. KaggleHub may require Kaggle access/configuration depending on the environment.

## Tools

Python, KaggleHub, pandas, NumPy, Matplotlib, statsmodels, scikit-learn.

## Limitations

Filling missing dates with zero assumes no recorded order means zero sales. The holdout is a simple benchmark; rolling-origin validation and additional seasonal models would strengthen the analysis. Metrics are generated when the notebook runs and are not hard-coded here. Forecasts are educational estimates, not operational demand commitments.
