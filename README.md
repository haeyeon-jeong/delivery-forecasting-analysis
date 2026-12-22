# Delivery Forecasting Analysis

## Author

Haeyeon Jeong

---

## Project Overview

This project analyzes historical delivery data from a company in the building materials industry to explore delivery trends and evaluate monthly delivery forecasting models.

The analysis examines relationships between delivery activity, housing market indicators, and weather conditions. The Jupyter Notebook also includes an exploratory analysis of delivery rescheduling patterns.

---

## Dataset

The project focuses on delivery operations in the Dallas, Texas area from January 2022 to March 2025.

| Dataset | Source | Period | Description |
|---|---|---|---|
| Company Delivery Data | Private Company | Jan 3, 2022 – Mar 17, 2025 | Daily delivery quantities, weights, and rescheduling records |
| Building Permits | [U.S. Census Bureau / FRED](https://fred.stlouisfed.org/series/DALL148BPPRIV) | Oct 2021 – Mar 2025 | Monthly residential building permits in the Dallas–Fort Worth area |
| Mortgage Rates | [Freddie Mac / FRED](https://fred.stlouisfed.org/series/MORTGAGE30US) | Oct 2021 – Mar 2025 | Monthly U.S. 30-year fixed mortgage rates |
| Weather | [NOAA](https://www.ncei.noaa.gov/cdo-web/search?datasetid=GHCND) | Jan 1, 2022 – Mar 31, 2025 | Daily precipitation and temperature at Dallas Love Field Airport |

Building permits and mortgage rate data were collected starting in October 2021, three months before the company delivery records, to support time-lag analysis of up to three months.

### Data Availability & Access

The company delivery dataset was provided for an educational project and is not publicly available. A limited sample is included in the Jupyter Notebook to illustrate the data structure.

The external datasets are publicly accessible through FRED and NOAA but are not included in this repository.

**Download Information**

- **Building Permits:** [FRED – DALL148BPPRIV](https://fred.stlouisfed.org/series/DALL148BPPRIV), monthly data from October 2021 to March 2025.
- **Mortgage Rates:** [FRED – MORTGAGE30US](https://fred.stlouisfed.org/series/MORTGAGE30US), downloaded at monthly frequency using FRED's frequency settings, from October 2021 to March 2025.
- **Weather:** [NOAA Climate Data Online](https://www.ncei.noaa.gov/cdo-web/search?datasetid=GHCND), Daily Summaries from Dallas FAA Airport (GHCND:USW00013960), January 1, 2022 – March 31, 2025. Includes precipitation and temperature data. Account access may be required for downloading.

---

## Methodology

### 1. Data Preparation & Exploration

- Cleaned daily delivery records and aggregated data for monthly analysis
- Examined delivery quantity and weight trends, including large and small deliveries
- Integrated delivery data with housing market and weather indicators
- Explored correlations and time-lagged relationships

### 2. Delivery Forecasting

- Compared a previous-month baseline with Linear Regression models (LR1–LR8)
- Evaluated housing market and weather features with different time lags
- Measured forecasting performance using MAE and RMSE

### 3. Additional Analysis: Delivery Rescheduling

- Explored daily rescheduling patterns and weather conditions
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

The LR8 model achieved a **21.2% lower MAE** than the baseline during the six-month test period (October 2024–March 2025).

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
├── report/
│   └── Delivery_Forecasting_Portfolio.pdf
│
├── .gitignore
└── README.md
```

---

## Project Files

- **[Jupyter Notebook](codes/Delivery_Forecasting_Portfolio.ipynb):** Python code, analysis results, and visualizations covering both delivery forecasting and rescheduling.
- **[Presentation PDF](report/Delivery_Forecasting_Portfolio.pdf):** Final presentation focusing on delivery trends, housing market and weather indicators, and forecasting model performance.

The notebook was developed in Google Colab. Saved outputs can be viewed on GitHub without running the code.

---

## Tools & Technologies

- Python
- Google Colab / Jupyter Notebook
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
