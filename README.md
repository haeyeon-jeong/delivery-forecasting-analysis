# Delivery Forecasting Analysis

## Author

Haeyeon Jeong

---

## Project Overview

This project analyzes historical delivery data from a company in the building materials industry to explore delivery trends and evaluate monthly delivery forecasting models.

The analysis examines relationships between delivery activity, housing market indicators, and weather conditions. The Jupyter Notebook also includes an exploratory analysis of delivery rescheduling patterns.

---

## Objective

- Analyze delivery quantity and weight trends over time
- Explore relationships between delivery activity, housing market indicators, and weather
- Evaluate whether external indicators improve monthly delivery forecasting
- Examine delivery rescheduling patterns as an additional analysis

---

## Dataset

This project analyzes delivery operations in the Dallas, Texas area from January 2022 to March 2025, using company records and external housing market and weather data.

| Dataset | Source | Period | Description |
|---|---|---|---|
| Company Delivery Data | Private Company | Jan 3, 2022 – Mar 17, 2025 | Daily delivery quantities, weights, and rescheduling records |
| Building Permits | [U.S. Census Bureau / FRED](https://fred.stlouisfed.org/series/DALL148BPPRIV) | Oct 2021 – Mar 2025 | Monthly residential building permits in the Dallas–Fort Worth area |
| Mortgage Rates | [Freddie Mac / FRED](https://fred.stlouisfed.org/series/MORTGAGE30US) | Oct 2021 – Mar 2025 | Monthly U.S. 30-year fixed mortgage rates |
| Weather | [NOAA](https://www.ncei.noaa.gov/cdo-web/search?datasetid=GHCND) | Jan 1, 2022 – Mar 31, 2025 | Daily precipitation and temperature at Dallas Love Field Airport |

### Data Availability & Access

The company delivery dataset was provided for an educational project and is not publicly available in full. A limited sample is included in the Jupyter Notebook to illustrate the data structure.

The external datasets are publicly accessible through FRED and NOAA but are not included in this repository.

As the original company dataset is not available, the notebook is provided for reference rather than full reproduction of the analysis.

**External Data Sources**

1. **Building Permits**
   - Source: [FRED – DALL148BPPRIV](https://fred.stlouisfed.org/series/DALL148BPPRIV)
   - Frequency: Monthly
   - Period: October 2021 – March 2025

2. **Mortgage Rates**
   - Source: [FRED – MORTGAGE30US](https://fred.stlouisfed.org/series/MORTGAGE30US)
   - Frequency: Monthly
   - Period: October 2021 – March 2025

3. **Weather**
   - Source: [NOAA Climate Data Online](https://www.ncdc.noaa.gov/cdo-web/)
   - Dataset: Daily Summaries
   - Station: Dallas FAA Airport (GHCND:USW00013960)
   - Period: January 1, 2022 – March 31, 2025
   - Variables: Precipitation and temperature
   - Data can be requested through NOAA Climate Data Online. Account access may be required for the download process.

---

## Methodology

### 1. Data Preparation

- Cleaned daily delivery records and handled incomplete observations
- Aggregated daily delivery data into monthly averages
- Integrated delivery data with housing market and weather indicators

### 2. Exploratory Data Analysis

- Examined annual and monthly delivery quantity and weight trends
- Compared large and small deliveries
- Analyzed correlations with mortgage rates, building permits, and weather
- Explored time-lagged relationships between delivery activity and external indicators

### 3. Delivery Forecasting

- Established a baseline using the previous month's delivery quantity
- Developed and compared Linear Regression models (LR1–LR8)
- Added housing market and weather features with different time lags
- Evaluated forecasting performance using MAE and RMSE

### 4. Additional Analysis: Delivery Rescheduling

- Explored daily rescheduling patterns
- Compared rescheduling activity across weather conditions
- Examined relationships between rescheduling and housing market indicators

---

## Results & Key Findings

### Delivery Trends

- Average daily delivery quantity declined from 2022 to 2024
- Small deliveries decreased by approximately **25.2%**, compared with **9.4%** for large deliveries

### Housing Market Indicators

- Building permits showed a positive correlation with delivery quantity (**r = +0.48**)
- Mortgage rates showed a negative correlation with delivery quantity (**r = −0.44**)
- Mortgage rates showed a stronger negative relationship with small deliveries at a three-month lag (**r = −0.61**)

### Forecasting Performance

| Model | MAE |
|---|---:|
| Baseline | 77.81 |
| LR8 | **61.33** |

The LR8 model, combining historical delivery quantities, housing market indicators, and weather features, achieved a **21.2% lower MAE** than the baseline during the six-month test period (October 2024–March 2025).

### Limitations

- Some months contained incomplete delivery records
- Forecasting was evaluated on only six test months
- Weather data came from a single weather station
- Correlations do not establish causation

---

## Project Structure

```text
delivery-forecasting-analysis/
│
├── codes/
│   └── Delivery_Forecasting_Portfolio.ipynb
│
├── data/
│   ├── DALL148BPPRIV.csv
│   ├── MORTGAGE30US_month.csv
│   └── DALLAS FAA AIRPORT.csv
│
├── report/
│   └── Delivery_Forecasting_Portfolio.pdf
│
├── .gitignore
└── README.md
```

---

## How to Run

1. Open `codes/Delivery_Forecasting_Portfolio.ipynb` in Google Colab.
2. Mount Google Drive and update the dataset paths to your authorized data location.
3. Install any required Python packages.
4. Run the notebook cells in order.

**Note:** The original company delivery dataset is not included in this repository. Full reproduction requires authorized access to the dataset.

---

## Presentation

- [Delivery Forecasting Presentation (PDF)](report/Delivery_Forecasting_Portfolio.pdf)

The presentation focuses on delivery forecasting, while the Jupyter Notebook includes both forecasting and rescheduling analyses.

---

## Tools & Technologies

- Python
- Google Colab / Jupyter Notebook
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- FRED and NOAA data sources

---

## Conclusion

- Identified delivery trends and relationships with housing market indicators
- Evaluated multiple Linear Regression models for monthly delivery forecasting
- Achieved a 21.2% reduction in MAE compared with the baseline over a six-month test period
- Explored delivery rescheduling patterns as an additional operational analysis
