# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A data science case study for iFood: coupon conversion propensity modeling. The goal is to predict which customer-offer pair has the highest probability of conversion, enabling marketing spend prioritization.

**Results:** AUC-ROC 0.859 on held-out clients; top 30% by score captures 52% of conversions (1.73× lift); top 65% captures 90% of conversions (−35% in sends).

## Execution Environment

The notebooks are designed for **Databricks with Serverless compute**. PySpark 4.1 is provided by Databricks — do not install it via `pip`. The `spark` session object is available implicitly; `dbutils` is used for filesystem operations.

### Install dependencies (non-Databricks environments)

```bash
pip install -r requirements.txt
```

> `pyspark` is commented out in `requirements.txt` intentionally — it's provided by Databricks Serverless.

### Run notebooks

```
1. Upload raw data files to: /Volumes/workspace/default/ifood_case/
2. Open notebooks/1_data_processing.ipynb in Databricks → Run All (~5 min)
3. Open notebooks/2_modeling.ipynb in Databricks → Run All (~2 min)
```

Notebook 2 reads the parquet produced by Notebook 1. They must run in sequence.

## Data

Raw files are not versioned. Place them at the Databricks volume path:

```
/Volumes/workspace/default/ifood_case/
├── profile.json      # 17,000 customers
├── offers.json       # 10 offers
└── transactions.json # 306,534 events
```

Obtain the files from `data/raw/README.md` instructions (the S3 URLs were inactive; files were provided directly by iFood).

The processed parquet is saved to:
```
/Volumes/workspace/default/ifood_case/processed/analytical_dataset.parquet
```
A copy is also checked into `data/processed/analytical_dataset.parquet/` (multi-part Snappy parquet).

## Architecture

### Two-notebook pipeline

**Notebook 1 (`1_data_processing.ipynb`) — PySpark**
- Loads and cleans the three source files
- Builds a point-in-time feature table with one row per `(customer, offer, received_day)`
- Produces `analytical_dataset.parquet` with 76,277 rows × 42 columns

**Notebook 2 (`2_modeling.ipynb`) — Pandas + XGBoost**
- Reads the parquet via PySpark, then converts to Pandas (dataset is ~33 MB)
- Trains and evaluates an XGBoost binary classifier
- Exposes SHAP analysis, lift curves, and a per-client offer ranking demo

There is no `src/` module; all logic lives in the notebooks for interactive Databricks use.

### Feature engineering (Notebook 1)

All behavioral features are **point-in-time**: calculated using only events with `event_day < received_day` for each offer reception. This eliminates temporal leakage.

Feature groups:
- **RFM**: `total_transactions`, `total_spent`, `avg_transaction_value`, `days_since_last_transaction`, etc.
- **Engagement**: `total_offers_received/viewed/completed`, `offer_view_rate`, `offer_completion_rate`, `days_since_last_offer_received`
- **By offer type**: `bogo_conversion_rate`, `discount_conversion_rate`
- **Customer-offer interactions**: `client_creditlimit_vs_offer_minvalue` (the key feature per SHAP), `client_avg_ticket_vs_offer_minvalue`, `offer_discount_vs_client_avg_spend`
- **Offer attributes**: type flags, `min_value`, `duration`, `discount_value`, channel flags
- **Demographics**: `age`, `gender_*` one-hot dummies, `credit_card_limit`, `days_since_registration`

### Target variable

`converted = 1` if the customer completed the offer within `[received_day, received_day + duration]`. The same `(customer, offer)` pair may be received multiple times; each reception is evaluated independently against its own window. The join uses `(customer_id, offer_id, received_day)` as the unique key.

### Modeling decisions (Notebook 2)

- **Informational offers excluded:** they have no `offer completed` event by design — `converted = 0` always. Training on them would teach a trivially separable feature, not a behavioral signal. They require a separate uplift model (v2 backlog).
- **GroupShuffleSplit by customer:** all rows for a given customer stay in one split. This prevents client leakage where RFM features would effectively "look up" known customers.
- **Correlation pruning at |r| > 0.85 (computed on train only):** 9 features removed (e.g., `conversion_rate`, `gender_F`, `is_discount`, `std_transaction_value`, `total_transactions`). For each correlated pair, the feature with lower absolute correlation with the target is dropped.
- **XGBoost baseline + early stopping:** no hyperparameter tuning (Optuna is backlog). Best iteration: 75 trees.

## Known Data Quirks

- **`age == 118` is a missing-value code**, not a real age. These 2,175 customers (12.8%) also have missing `gender` and `credit_card_limit`. The code replaces age 118 with `NULL`; other nulls are kept for XGBoost to handle natively.
- **`transactions.json` `value` field has two `offer_id` key formats:** `offer_id` and `offer id` (with a space). The code uses `coalesce(col("value.offer_id"), col("value.\`offer id\`"))` to capture both.
- **2,962 duplicate `offer completed` events** were removed via `dropDuplicates(["account_id", "event", "time_since_test_start"])`. These corrupted the target variable before cleaning.
- **`has_email` is constant** (present in all 10 offers). Detected in EDA, dropped before modeling — it carries zero signal.
- **`days_since_registration`** uses `max(registered_on)` across all customers as the snapshot date (20180726), not today's date, to ensure reproducibility.
