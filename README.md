# Australian Beer Production Forecasting in R

## 🇵🇱 Opis projektu

Projekt jest studium przypadku dotyczącego analizy i prognozowania kwartalnej produkcji piwa w Australii w latach 1956–1994. Analiza została wykonana w języku R zgodnie z metodyką CRISP-DM.

Początkowo projekt zakładał wykorzystanie Naiwnego Klasyfikatora Bayesa, jednak w toku analizy wykazano, że metoda ta nie jest odpowiednia dla jednowymiarowego szeregu czasowego o charakterze ilościowym. Problem został więc przeformułowany z klasyfikacji na regresję i prognozowanie.

W projekcie przeprowadzono pełny proces analityczny: wczytanie danych, ocenę jakości, czyszczenie anomalii, imputację braków, eksploracyjną analizę danych, analizę sezonowości, dekompozycję szeregu czasowego, testy stacjonarności, analizę punktów przełamania trendu oraz porównanie modeli prognostycznych.

## 🇺🇸 Project Description

This project is a case study on quarterly beer production forecasting in Australia from 1956 to 1994. The analysis was conducted in R following the CRISP-DM methodology.

The initially assigned method was Naive Bayes, but the analysis showed that it is not suitable for a univariate quantitative time series. Therefore, the research problem was reformulated from classification to regression and forecasting.

The project covers the full analytical workflow: data loading, quality assessment, anomaly cleaning, missing value imputation, exploratory data analysis, seasonality analysis, time series decomposition, stationarity testing, structural break analysis, and comparison of forecasting models.

---

## Main Workflow

- Business understanding and problem definition
- Data loading from Excel files
- Data quality assessment
- Detection and correction of anomalies
- Missing value imputation
- Exploratory Data Analysis
- Seasonality and trend analysis
- Time series decomposition
- ACF/PACF analysis
- Stationarity testing
- Structural break detection
- Model comparison and forecasting
- Technical report generation in RMarkdown

---

## Tech Stack

- R
- RMarkdown
- tidyverse
- ggplot2
- forecast
- tseries
- imputeTS
- e1071
- Metrics
- readxl
- HTML report generation

---

## Repository Structure

```text
australian-beer-production-forecasting-r/
├── README.md
├── data/
│   ├── beer_production.xlsx
│   └── Total_beer_available_for_consumption.xlsx
├── reports/
│   └── beer_production_case_study.html
└── src/
    └── beer_production_case_study.Rmd
