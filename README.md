# Olympic Swimming Forecasting
*Comparative analysis of time series models on Olympic swimming evolution*

## Project Overview
This project develops and compares time series models (Shifted Exponential Decay, Holt's Damped Trend, and ARIMA) to forecast Olympic swimming gold medalist times over a five-season horizon. Exploratory data analysis for selected events gives rise to preliminary historical trends and an understanding of appropriate models. Each model is tested on out-of-sample observations, using metrics such as Mean Error, Mean Squared Error, Mean Absolute Percentage Error, and prediction interval growth to quantify bias, overall performance, and uncertainty. They are also assessed on how realistic these projections are in the context of future Olympic swimming events. 

## Primary Objectives
* Clean and preprocess finalist dataset
* Ensure each feature assumes the correct data type
* Understand preliminary trends on the historical data of Olympic seasons
* Identify which model is most closely following recent trends in the fastest swimming times for that event
* Identify which model consistently has the best performance when testing them on the validation set
* Determine whether these forecasts make sense in context of the evolution of Olympic swimming

## Methods
### Preprocessing
* Removed null values
* Removed "Disqualified", "Did not finish", and "Did not start" from the Results feature
* Expressed all entries in the Results feature in seconds

### Models
* Shifted Exponential Decay
* Holt's Damped Trend
* ARIMA(1, 1, 0)

### Model Evaluation
* Mean Error (ME)
* Mean Squared Error (MSE)
* Mean Absolute Percentage Error (MAPE)
* Prediction intervals
* $p$-values

### Events
* Womens 100m Freestyle
* Womens 200m Backstroke
* Womens 4x100m Medley
* Mens 4x100m Medley
* Mens 200m Butterfly

## Notable Results
* Analysis on five events revealed a convex, decaying trend, where medalist times drop steeply before tapering off in the recent Olympic seasons, closely resembling a weakly stationary series
* Concluded that implementing multi-step forecasts for gold medalist times requires adjusting for conservative estimates in historical trend curves, as univariate time series models frequently overestimate out-of-sample validation times (ME $<$ 0)
* Holt’s Damped Trend proved most consistent among the five tested events, delivering under 1\% validation MAPE while avoiding both plateaus in times as well as inflated forecast uncertainty
* The resulting parameters for each model may not always perfectly extrapolate over a broader horizon (i.e. asymptote boundary for Shifted Exponential Decay, damping parameter in Holt's Damped Trend, and lag-1 coefficient for ARIMA(1, 1, 0)
* Identified moderated parameter tuning, incorporating drift, and restricting the window observations as plausible improvements to overestimation and reliable forecasts


## Repository Structure
```
OlympicSwimmingForecasting/
│             
├── code/
│   ├── 2 - The Olympic Swimming Dataset, Objectives
│   ├── 3 - Preprocessing and Data Preparation
│   ├── 4 - Exploratory Data Analysis
│   └── 6 - Time Series Analysis
│
├── DAX/
│   └── Measures
│
├── report/
│   └── FrenchMotorClaimsAnalysisRGC.pdf
│
└── README.md
```

## Technologies
### Data
Link to Olympic Swimming Table: https://www.kaggle.com/datasets/datasciencedonut/olympic-swimming-1912-to-2020

### Software
* Python
* Excel
* PowerQuery
* PowerBI

### Packages
* Pandas
* Numpy
* Altair
* Scipy (curve_fit)
* Matplotlib
* Sklearn
* Seaborn
* Datetime
* Time
* Plotly
* Statsmodels (Holt, ARIMA)

## Dashboard
<img width="1452" height="814" alt="Screenshot (7975)" src="https://github.com/user-attachments/assets/2c280d96-bc34-4d0a-8bcf-0c49c56bb3fe" />

Created via PowerBI

## Report
<img width="566" height="449" alt="output_9_1" src="https://github.com/user-attachments/assets/9d3be8a8-ddbe-48c1-88c1-130fb2583301" />
<img width="1189" height="590" alt="output_30_0" src="https://github.com/user-attachments/assets/02e002ec-e133-4334-925b-d0aee56e9fe0" />
See report/OlympicSwimming.pdf

## Skills Demonstrated
* Data Preprocessing and Cleaning
* Data Types
* Exploratory Data Analysis
* Time Series Models
* Out-of-sample validation
* Validation metrics: ME, MSE, MAPE
* Python Data Visualization: seaborn, matplotlib
* Forecasting
* Autoregressive Models
* Moving Average Models
* Smoothing and Exponential Smoothing
* DAX Measures
* Dashboards
* Sliders
