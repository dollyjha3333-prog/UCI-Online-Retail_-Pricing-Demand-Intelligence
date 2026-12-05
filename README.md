UCI Online Retail — Pricing & Demand Intelligence

End-to-end pricing and demand analysis of the UCI Online Retail dataset (UK-based gift retailer, Dec 2010 – Dec 2011): data-quality audit, price elasticity by SKU, inferred promotional lift, anomaly detection and a 3-month demand forecast, delivered as an interactive HTML report built in Google Colab.

Business questions
How clean is the transaction data, and what has to be excluded before analysis?
Which SKUs, countries and months drive revenue?
How price-sensitive is demand, and for which products?
What does a promotion actually do to unit volume?
What does demand look like for Jan–Mar 2012?
Dataset
	
Transactions	541,909 rows · 25,900 invoices
SKUs / customers / countries	4,070 / 4,372 / 38
Period	1 Dec 2010 – 9 Dec 2011
Sales revenue (excl. returns)	≈ £10.6M

Data-quality findings: 24.9% of rows have no CustomerID, 5,268 duplicate rows, 10,624 negative-quantity rows (returns/cancellations), 2,515 zero-price rows, and 20% of SKU-days show more than one price.

Key findings
Seasonality: revenue peaks in November 2011 (£1.50M); Sep–Nov is the strongest quarter. The UK is ~85% of revenue.
Price elasticity: across 2,253 SKUs the median elasticity is −1.45; 1,065 are highly elastic (< −1.5) and 1,020 elastic (−1.5 to −0.5). Only 124 are inelastic. Most of the range is price-sensitive.
Positive elasticities (44 SKUs) have low R² and are treated as noise, not as "price-insensitive" products.
Promotions: on 1,291 SKUs with both promo and normal days, median volume lift is ~+103% (promo day = price > 20% below its 30-day rolling median). The mean (+391%) is inflated by SKUs with a single promo day, so the median is the figure to quote.
Anomalies: 9 days flagged (|z| > 2.5); 6 are Sundays (structural low-trade day), 2 are spikes (18 Jan, 9 Dec) consistent with bulk B2B orders.
Forecast — and its limits

Holt linear smoothing on monthly units, with a seasonal-naive baseline (same month in 2011) alongside it.

The data ends on 9 Dec 2011, so December is a partial month and is flagged in the charts rather than treated as a demand crash.
With only 13 months, seasonality cannot be learned; the forecast is a trend baseline, indicative only. The two methods are shown together on purpose so the spread is visible.
How to run (Google Colab)
Open UCI_Online_Retail_FIXED.ipynb in Google Colab.
Runtime → Run all.
When prompted, upload data.json (the pre-processed tables and charts).
retail_analysis.html is generated and downloaded automatically. Open it in any browser (internet needed for the Plotly CDN).

The notebook uses whatever filename Colab gives the upload (e.g. data (1).json), so no manual renaming is needed.

Repository contents
File	Purpose
UCI_Online_Retail_FIXED.ipynb	Colab notebook: upload → validate → forecast → build report
data.json	Pre-processed tables + Plotly charts
retail_analysis.html	Interactive report (output)
Tech stack

Python · pandas · NumPy · statsmodels (Holt) · Plotly · Google Colab

Next steps
Add a seasonal model once ≥ 2 full years of data are available.
Re-estimate elasticity with a log-log regression controlling for seasonality and promo days.
Require a minimum number of promo days per SKU before reporting lift.
