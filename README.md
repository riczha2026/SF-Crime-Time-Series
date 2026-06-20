# Modeling San Francisco Crime

### Time Series Analysis of Monthly Reported Incidents (2003–2015)

*PSTAT 174 — Time Series Final Project*
**Author:** Richard Zhang

---

## Overview

This project investigates whether monthly crime activity in San Francisco can be modeled and reliably forecast one year into the future. Using the [San Francisco Crime Classification dataset](https://www.kaggle.com/competitions/sf-crime/overview) from Kaggle, incident-level police reports are aggregated into monthly crime counts and analyzed as a time series.

The series is split into a training set and a 12-month test set. After exploratory analysis revealed a wide hyperbolic (U-shaped) trend and clear annual seasonality, the data was made stationary through seasonal and regular differencing. ACF and PACF plots were then used to propose three candidate SARIMA models.

After stationarity, invertibility, and extensive residual diagnostic checks (Shapiro-Wilk, Box-Pierce, Box-Ljung, and McLeod-Li tests), the final model selected was:

$$SARIMA(1, 1, 1)(2, 1, 0)_{12}$$

This model forecast 12 months ahead, and all actual test observations fell within the 95% prediction interval, with forecast points tracking the true series well.

---

## Methodology

1. **Data cleaning & aggregation** — Combine the Kaggle train/test CSVs, aggregate incident timestamps into monthly counts, and drop the incomplete final month (May 2015).
2. **Train/test split** — Reserve the most recent 12 months for testing; use the remainder for training.
3. **Exploratory data analysis** — Histogram, time series plot, and additive decomposition to assess trend, seasonality, and variance.
4. **Differencing** — Apply seasonal (lag 12) and regular (lag 1) differencing; compare variances to confirm the series is stationary without over-differencing.
5. **Model identification** — Read ACF/PACF of the differenced series to propose three candidate SARIMA models.
6. **Model fitting & validation** — Fit with `arima()`, check roots with `polyroot()` for stationarity/invertibility, compare AICc, and run residual diagnostics.
7. **Forecasting** — Use the chosen model to forecast 12 months and compare against the held-out test set.

---

## Repository Contents

| File | Description |
|------|-------------|
| `*.Rmd` | R Markdown source for the full report (analysis, plots, and code) |
| `README.md` | This file |

---

## ⚠️ Dataset Access

**The dataset is not included in this repository** because the file is too large for GitHub.

To run the analysis, you must download the data yourself from Kaggle:

1. Go to the competition page: **https://www.kaggle.com/competitions/sf-crime/overview**
2. The dataset is part of a Kaggle **competition**, so you will need to **join the competition** before you can access the data files.
3. Download the `train.csv` and `test.csv` files.
4. Update the file paths in the R Markdown file (the `read_csv("Data File Path")` calls) to point to wherever you saved the CSVs.

---

## Requirements

This analysis was written in R. The following packages are used:

- `readr`
- `dplyr`
- `knitr`
- `kableExtra`
- `lubridate`

Install them in R with:

```r
install.packages(c("readr", "dplyr", "knitr", "kableExtra", "lubridate"))
```

---

## How to Run

1. Download the dataset from Kaggle (see **Dataset Access** above).
2. Open the `.Rmd` file in RStudio.
3. Update the data file paths to match your local CSV locations.
4. Knit the document to reproduce the report, plots, and results.

---

## Acknowledgments

Thanks to Professor Raya Feldman for her guidance in identifying a suitable dataset and for her lecture materials throughout PSTAT 174 at UC Santa Barbara.

## References

- Feldman, R. (2026). *Lecture Notes for PSTAT W 174/274.* Department of Statistics and Applied Probability, University of California, Santa Barbara.
- Kaggle. *San Francisco Crime Classification: Predicting crime categories from time and location.* https://www.kaggle.com/competitions/sf-crime/overview
