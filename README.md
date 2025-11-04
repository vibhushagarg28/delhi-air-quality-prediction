## Delhi Air Quality Prediction (2022–2024)

A data-driven machine learning project analyzing and predicting Delhi's Air Quality Index (AQI) using pollutant and weather data.  
This notebook demonstrates exploratory data analysis, feature engineering, and regression-based AQI prediction.

## Overview

Delhi experiences severe air pollution every winter due to emissions, weather inversion, and crop residue burning.  
This project aims to:

- Analyze trends of key pollutants (PM2.5, PM10, NO₂, SO₂, CO, O₃)
- Correlate AQI with meteorological parameters
- Build a regression model to predict AQI
- Visualize year-wise and seasonal AQI variation

##  Dataset

**Source:** CPCB portal / OpenAQ / Kaggle (Delhi Air Quality data)  
**Time Period:** 2022–2024  
**Features Used:**
- Pollutants : PM2.5, PM10, NO₂, SO₂, CO, O₃ 
- Weather , Temperature (°C), Humidity (%), Wind Speed (m/s) 
- Target : **Air Quality Index (AQI)**

##  Methodology
1. Data Loading & Cleaning**
- Handled missing values and inconsistent column names
- Converted date to datetime format and extracted year/month

2. Exploratory Data Analysis
- Visualized pollutant and weather trends
- Compared seasonal and yearly AQI patterns

3. Feature Engineering
- Correlation analysis between pollutants and AQI

4. Model Building
- Linear Regression model (`scikit-learn`)
- Train-test split and model evaluation using R² and MAE(mean absolute error)

5. Visualization
- Yearly average AQI trend (barplot)
- Actual vs Predicted AQI (scatterplot)


## Results

- AQI strongly correlated with **PM2.5** and **PM10**
- Winter months showed the highest AQI values (worst air quality)
- Regression model achieved good prediction consistency on test data
- Data and visualization highlight Delhi’s worsening winter smog pattern


## Tech Stack

- Language: Python  
- Libraries: pandas, numpy, matplotlib, seaborn, scikit-learn, datetime  
