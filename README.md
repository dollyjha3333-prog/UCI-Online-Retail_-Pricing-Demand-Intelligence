# 🛍️ UCI Online Retail — Pricing & Demand Intelligence

**An end-to-end analytics pipeline turning 541K raw e-commerce transactions into pricing strategy, demand forecasts, and anomaly alerts.**

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458.svg)](https://pandas.pydata.org/)
[![Plotly](https://img.shields.io/badge/Plotly-Interactive%20Viz-3F4F75.svg)](https://plotly.com/python/)
[![SciPy](https://img.shields.io/badge/SciPy-Statistics-8CAAE6.svg)](https://scipy.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

📊 **[View the Live Interactive Report →](retail_analysis.html)**

---

## 📌 Overview

This project analyzes the **UCI Online Retail dataset** (Dec 2010 – Dec 2011, a UK-based online gift retailer) to answer four questions that sit at the core of commercial pricing and demand strategy:

1. **What is actually driving revenue** — which SKUs, which markets, which months?
2. **How sensitive is demand to price?** (price elasticity, SKU-by-SKU)
3. **Do promotions work, and by how much?** (promotional lift analysis)
4. **What happens next?** (short-horizon demand forecasting) and **what already went wrong?** (statistical anomaly detection)

The output is a single, self-contained, interactive HTML report — no dashboard server required — built entirely with open-source Python tooling.

---

## 🎯 Business Problem

Retail and e-commerce teams routinely make pricing and promotion decisions with incomplete information: which products can absorb a price increase without losing volume, which ones are commoditized and purely price-driven, and whether a markdown campaign is genuinely lifting demand or just cannibalizing future sales. This project builds the analytical foundation to answer those questions quantitatively rather than by intuition, using transaction-level data as the single source of truth.

---

## 🧠 Methodology

The analysis follows a standard applied data science workflow — audit, clean, explore, model, validate, communicate:

### 1. Data Quality Audit
Before any modeling, the raw transactional data (541,909 rows) was profiled for structural issues: missing customer IDs, cancelled orders, duplicate rows, and negative/zero-price records — all of which materially bias downstream pricing and demand metrics if left unhandled.

### 2. Cleaning & Feature Engineering
- Removed logical duplicates and invalid price/quantity records
- Isolated cancellations (`InvoiceNo` starting with "C") from genuine sales
- Derived monthly aggregates: revenue, units sold, active customers, invoice counts, and average order value
- Flagged day-over-day SKU price-change events to identify pricing experiments already present in the data

### 3. Price Elasticity Modeling
For each SKU with sufficient price variation, elasticity of demand was estimated via **log-log regression** (`% Δ quantity / % Δ price`), with model fit quality (R²) tracked per SKU to separate statistically reliable elasticity estimates from noisy ones.

### 4. Promotional Lift Analysis
A "promo day" is defined as any SKU-day where the weighted unit price falls more than 20% below its trailing 30-day rolling median. Volume lift is then measured as the percentage change in units sold during promo vs. non-promo periods for the same SKU — isolating the causal-adjacent effect of discounting from general demand trends.

### 5. Demand Forecasting
Aggregate monthly unit demand was forecast three months forward using **Holt's Linear Exponential Smoothing**, with 80% confidence intervals, alongside individual SKU-level forecasts for the four highest-volume products.

### 6. Anomaly Detection
Daily demand was tested for statistical outliers using a **z-score on log-transformed quantity** (|z| > 2.5), which flags unusual spikes or drops while dampening the distortion large-volume days would otherwise cause on a raw scale.

### 7. Reporting Layer
All outputs — KPI cards, Plotly charts, and detail tables — are compiled into a single responsive HTML report with no external server dependency, making the analysis shareable as a static artifact.

---

## 📈 Key Results

### Data Audit
| Metric | Value |
|---|---|
| Transaction rows | 541,909 |
| Unique invoices | 25,900 |
| Unique SKUs | 4,070 |
| Customers with ID | 4,372 |
| Countries | 38 |
| Missing customer IDs | 24.93% |
| Cancelled rows | 1.71% |
| Duplicate rows | 5,268 |

### Price Elasticity of Demand
- **2,253 SKUs** had sufficient data for elasticity estimation
- **Median elasticity: −1.45** — the typical product in this catalog is price-elastic (a 1% price cut drives >1% volume gain)
- **1,065 SKUs** classified as highly elastic vs. **124** inelastic — implying most of the catalog is better suited to volume-driven pricing than premium positioning
- **44 SKUs** showed a positive elasticity coefficient, a signal worth flagging for further review (Veblen-good behavior, data noise, or confounded promotions)

### Promotional Lift
- **1,291 SKUs** had enough data to measure promo response
- **Median volume lift: 103%** — promotions roughly double unit demand for a typical SKU
- **Mean lift: 391%**, pulled up by a small number of extreme responders — a strong argument for using the median, not the mean, when setting promo expectations

### Demand Forecast (3-Month Horizon, Holt Linear Smoothing, 80% CI)
| Month | Forecast (units) | CI Low | CI High |
|---|---|---|---|
| Jan 2012 | 530,573 | 346,761 | 714,384 |
| Feb 2012 | 539,152 | 279,204 | 799,101 |
| Mar 2012 | 547,732 | 229,361 | 866,103 |

### Anomaly Detection
**9 anomalous days** identified (|z| > 2.5 on log-quantity), including two clear demand spikes (Jan 18 and Dec 9, 2011 — likely bulk B2B orders given revenue jumps to £95,948 and £200,901 respectively). Notably, **6 of the 9 anomalies fall on Sundays**, indicating a structural low-trade pattern rather than genuine anomalies — a useful reminder that statistical outlier detection needs a calendar-aware sanity check before being acted on.

### Top Revenue Drivers
The top single SKU (`22423` — Regency Cakestand 3 Tier) generated **£174,157** in revenue from 13,851 units, while `23843` (Paper Craft, Little Birdie) led on volume with 80,995 units sold — illustrating the classic revenue-vs-volume split that pricing strategy needs to account for.

---

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| Data manipulation | `pandas`, `numpy` |
| Statistics & modeling | `scipy.stats`, log-log regression, Holt exponential smoothing |
| Visualization | `plotly` (Express + Graph Objects, subplots) |
| Reporting | Hand-built responsive HTML/CSS report, embedded Plotly.js |
| Environment | Google Colab / Jupyter Notebook |

---

## 📂 Repository Structure

```
├── UCI_Online_Retail.ipynb     # Full analysis notebook (data load → modeling → report generation)
├── retail_analysis.html        # Self-contained interactive report (open directly in a browser)
├── README.md                   # This file
```

---

## ▶️ How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/<your-username>/uci-online-retail-analysis.git
   cd uci-online-retail-analysis
   ```
2. Open `UCI_Online_Retail.ipynb` in Jupyter or Google Colab
3. Run all cells — the notebook rebuilds every DataFrame, regenerates all 10 Plotly figures, and writes a fresh `retail_analysis.html`
4. Open `retail_analysis.html` in any browser to explore the interactive report (no server needed)

---

## 🔍 Limitations & Next Steps

- Elasticity estimates rely on observed price variation within the dataset; SKUs with limited price movement were excluded and would benefit from a longer observation window
- Promotional lift is measured via association, not a controlled experiment — a proper causal design (e.g., synthetic control or matched SKU pairs) would sharpen the estimate
- The forecast horizon is intentionally short (3 months) given the ~1-year data window; a longer history would support seasonal decomposition and a SARIMA/Prophet comparison
- Anomaly detection currently flags at the aggregate level — a natural extension is SKU-level and country-level anomaly monitoring

---

## 👤 About

Built as an applied exercise in retail pricing analytics and demand modeling — combining data quality auditing, statistical estimation, and forecasting into a single decision-support artifact.

**Dataset**: [UCI Online Retail Data Set](https://archive.ics.uci.edu/dataset/352/online+retail)
