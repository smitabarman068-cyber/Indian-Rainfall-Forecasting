# Indian Rainfall Forecasting Using Time Series Analysis

## About the Project

**Indian Rainfall Forecasting** is a Python-based time series analysis project that predicts future rainfall using historical Indian weather data.

The project uses ARIMA and SARIMA models to analyze monthly rainfall patterns and forecast rainfall for the next 24 months.

## Objectives

- Analyze historical rainfall data.
- Convert daily rainfall records into monthly data.
- Understand rainfall trends and seasonal patterns.
- Check data stationarity.
- Apply ARIMA and SARIMA forecasting models.
- Compare model performance using evaluation metrics.
- Forecast rainfall for 24 months.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn

## Dataset

- Source: Indian weather rainfall Excel dataset.
- Original records: 970,339.
- Original columns: 15.
- Monthly observations after aggregation: 122.
- Date range: January 2015 to February 2025.

Daily rainfall records are grouped by station and month, then averaged across stations to create a monthly rainfall time series.

## Project Workflow

1. Import required libraries.
2. Load the rainfall dataset.
3. Perform data inspection and cleaning.
4. Convert daily rainfall data into monthly data.
5. Create a monthly time index.
6. Visualize rainfall patterns.
7. Check stationarity using ADF and KPSS tests.
8. Apply log transformation.
9. Perform first differencing and seasonal differencing.
10. Split data into training and testing datasets.
11. Build the ARIMA model.
12. Build the SARIMA model.
13. Forecast rainfall for 24 months.
14. Evaluate and compare both models.
15. Visualize future rainfall predictions.

## Models Used

### 1. ARIMA

ARIMA (AutoRegressive Integrated Moving Average) is a time series forecasting model that uses previous observations and trends to predict future values.

Model parameters: `order=(1,1,1)`

### 2. SARIMA

SARIMA (Seasonal AutoRegressive Integrated Moving Average) is an extension of ARIMA that considers seasonal patterns in time series data.

Model parameters:
- Order: `(1,1,1)`
- Seasonal Order: `(1,1,1,12)`

The seasonal period of 12 represents a yearly pattern in monthly rainfall data.

## Model Evaluation

The models are evaluated using MAE and RMSE.

| Model | MAE | RMSE |
|---|---:|---:|
| ARIMA | 118.98 | 166.92 |
| SARIMA | 23.22 | 33.18 |

**Result:** SARIMA performed better on the test dataset because it achieved lower MAE and RMSE values than ARIMA.

## Future Forecasting

Both models are used to forecast monthly rainfall for 24 months, from March 2025 to February 2027.

SARIMA captures seasonal rainfall variations more clearly than ARIMA in this project.

## Conclusion

This project demonstrates how time series analysis can be used for rainfall forecasting. ARIMA and SARIMA models were compared, and SARIMA achieved better results on the test dataset by capturing seasonal rainfall patterns.

## Project Type

Machine Learning | Time Series Analysis | Rainfall Forecasting

## Author

Smita Barman
