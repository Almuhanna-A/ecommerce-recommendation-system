# E-Commerce Sales Analytics & Recommendation System

CS481 Big Data Analytics group project, Prince Sultan University (Prof. Wadii Boulila,
November 2026). Builds an implicit-feedback ALS recommender on a year of UK online-retail
transactions, tunes it against a held-out split, and visualizes the results in an
Apache Superset dashboard.

Team: Abdulrahman Alzahrani (222110225) · Mohammed Aljarbou (221110338) ·
Ahmed Almuhanna (221211358)

This repo currently holds the presentation only. The notebook, trained ALS/StringIndexer
artifacts, and processed CSVs are on a teammate's machine and aren't uploaded here yet.

## The question

Can implicit ALS learn useful purchase patterns and improve top-10 recommendations after
tuning? Scope: historical purchases → offline rankings, not real-time serving.

Pipeline: Ingest → Clean → Explore → Engineer → ALS train + tune → Visualize.
Deliverable: an explainable Spark recommendation prototype plus a five-chart Superset
dashboard.

## Data

Kaggle/UCI Online Retail dataset: 541,909 invoice line items, 8 original columns, UK-based
retailer, 1 Dec 2010 – 9 Dec 2011. Each row is one product line within an invoice, not a
complete order. Stack: Google Colab, PySpark 4.0.5, Spark SQL + Spark MLlib, Docker + Apache
Superset.

## Cleaning

541,909 raw lines → 392,692 cleaned lines (27.54% removed). The diagnostic categories below
overlap, so they don't sum to the total removed:

| Issue | Count |
|---|---:|
| Missing CustomerID | 135,080 |
| Cancellation lines | 9,288 |
| Non-positive quantity | 10,624 |
| Non-positive unit price | 2,517 |
| Exact duplicates | 5,268 |
| Missing description | 1,454 |

Rules: drop missing user keys, exclude cancelled invoices, require positive quantity and
unit price, remove duplicates, parse timestamps.

## What the data shows

The United Kingdom accounts for roughly 7.29M in recorded sales units — these patterns
describe one retailer, not global e-commerce. Sales trend up through late 2011, peaking in
November (December 2011 covers only nine days of data). Product 85123A is the most popular
code, with 1,978 distinct invoices. Customer activity is uneven: customer 12748 placed 209
invoices, 14911 placed 201.

## Turning purchases into an implicit-feedback matrix

ALS needs numeric user IDs, item IDs, and a purchase-strength signal:

1. Exclude nine non-product service codes (POST, BANK CHARGES, and similar).
2. Count distinct invoices for each (CustomerID, StockCode) pair.
3. Compress frequency logarithmically: interaction strength = ln(1 + PurchaseCount), so
   repeat buys don't dominate.
4. Encode StockCode to an integer item ID with a StringIndexer.

Result: 266,221 user–product pairs across 4,334 modeled users and 3,659 modeled products.
The generated "rating" is a purchase-strength signal, not a star rating or a probability.

## Training and tuning

An 80/20 stratified-by-time split gives 212,975 training and 53,246 test interactions.
Baseline: rank 10, regParam 0.1, maxIter 8, alpha 10.0, implicitPrefs=True. A manual
two-fold grid search compared four configurations on the training partition, scored by
Precision@10 and Recall@10:

| Rank | regParam | Precision@10 | Recall@10 |
|---:|---:|---:|---:|
| 10 | 0.05 | 0.1397 | 0.0827 |
| 10 | 0.10 | 0.1398 | 0.0829 |
| 20 | 0.05 | 0.1535 | 0.0971 |
| **20** | **0.10** | **0.1549** | **0.0984** |

Selected: rank = 20, regParam = 0.1.

## Held-out results

Tuning improved both ranking metrics on the reserved test split (evaluated warm-start only,
53,173 evaluable interactions, top-10 chosen from up to 150 candidates per user):

| Metric | Original ALS | Tuned ALS | Change |
|---|---:|---:|---:|
| Precision@10 | 9.93% | 12.12% | +2.19 pp |
| Recall@10 | 11.00% | 14.17% | +3.17 pp |

Example: customer 13801 was recommended a Natural Slate Heart Chalkboard and a small Heart
of Wicker.

## Dashboard

A Docker-hosted, PostgreSQL-backed Apache Superset dashboard with 3 KPI cards and 5 charts:
total sales (8.89M), customers (4,338), products (3,659), top-10 countries by sales, monthly
sales trend, top-50-customer treemap, top-15 products, and the ALS before/after comparison.

## Limitations and future work

A proof of concept with bounded conclusions: offline evaluation only, warm-start users,
one retailer and one year of data. Planned next steps: chronological (not random) validation,
full-catalog ranking instead of a capped candidate pool, a cold-start fallback for new users,
and live business testing.

## Files

- `docs/CS481_Ecommerce_Presentation.pdf` — full presentation with all figures and tables above.

Part of the [almuhanna-a.github.io](https://almuhanna-a.github.io) portfolio.
