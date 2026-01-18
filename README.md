# Seasonal ARIMA Modeling of Weekly Influenza Trends

## Overview
This project studies and forecasts weekly influenza activity using **Seasonal ARIMA (SARIMA)** models.  
The primary objective is to model temporal dependence and seasonality in epidemiological time-series data and to generate statistically valid forecasts with uncertainty quantification.

The project follows a classical **time-series analysis framework**, emphasizing model assumptions, diagnostics, and interpretability.

---

## Data Description
- **Frequency:** Weekly
- **Time Span:** Multiple years
- **Target Variable:** Influenza activity index
- **Structure:** Univariate time series after preprocessing

The original time variable is provided as weekly intervals and is converted to a proper datetime index prior to analysis.

---

## Methodology

### 1. Data Preprocessing
- Converted weekly ranges into a single datetime index (week start).
- Ensured chronological ordering and regular weekly frequency.
- Selected a single target variable to satisfy univariate modeling assumptions.

---

### 2. Exploratory Analysis
- Time-series visualization revealed strong annual seasonality and non-stationarity.
- Seasonal patterns suggested a periodicity of **52 weeks**, consistent with influenza cycles.

---

### 3. Seasonal Decomposition
The series was decomposed into:
- **Trend**
- **Seasonal component**
- **Residual component**

Decomposition confirmed that seasonality is the dominant source of variation, motivating the use of a seasonal model.

---

### 4. Autocorrelation Analysis
- Seasonal differencing was applied to remove annual effects.
- **ACF and PACF plots** of the differenced series were used to assess short-term dependence.
- The plots suggested that low-order AR and MA terms are sufficient.

---

### 5. Model Specification
A SARIMA model was selected with the following structure:

SARIMA(1,1,1)(1,1,1,52)

- Non-seasonal differencing addresses residual trend.
- Seasonal differencing accounts for annual periodicity.
- Model selection prioritizes parsimony.

---

### 6. Model Diagnostics
Model adequacy was assessed using:
- Residual time series plots
- Residual ACF
- Normal Q–Q plots

Diagnostics indicate no remaining autocorrelation, suggesting that the model sufficiently captures the dependence structure of the data.

---

### 7. Model Evaluation
A time-respecting train–test split was used for evaluation.
- The final two years of observations were held out as a test set.
- Forecast accuracy was assessed using **Root Mean Squared Error (RMSE)**.

The model achieved an RMSE of approximately **16**, reflecting reasonable predictive accuracy given the high variability during outbreak periods.

---

### 8. Forecasting
- A 52-week ahead forecast was generated.
- Forecasts include confidence intervals to quantify uncertainty.
- Predicted values preserve seasonal structure while reflecting increasing uncertainty over time.

---

## Results
- Strong annual seasonality is successfully modeled.
- Forecasts align with historical seasonal patterns.
- Prediction uncertainty increases with forecast horizon, as expected in time-series settings.

---

## Limitations
- The model is univariate and does not incorporate external predictors.
- Extreme outbreak events are difficult to capture using linear time-series models.
- Assumes stable seasonal structure over time.

---

## Conclusion
This project demonstrates a complete **classical time-series modeling pipeline** using SARIMA.  
The results show that SARIMA provides an interpretable and statistically sound baseline for forecasting seasonal epidemiological data, while also highlighting the challenges posed by irregular outbreak dynamics.

---

## Author
**Teerth Gupta**  
MSc Statistics & Data Science

