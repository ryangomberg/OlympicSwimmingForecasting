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

### Models

### Model Evaluation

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
├── report/
│   └── FrenchMotorClaimsAnalysisRGC.pdf
│
└── README.md
```

## Technologies
### Data

### Software

### Packages


## Report
See report/OlympicSwimming.pdf

## Skills Demonstrated
