# DMD-Electric-load-forecasting
# DMD-Electric-load-forecasting

## Overview
This project implements **Dynamic Mode Decomposition (DMD)** and **Dynamic Mode Decomposition with Control (DMDc)** to forecast Indian electric power demand across short-term (**24-hour**) and medium-term (**168-hour / 7-day**) horizons. 

To overcome the open-loop exponential drift commonly seen when propagating DMD eigenmodes over multi-day horizons, this pipeline introduces **seasonal baseline detrending**, high-energy SVD rank truncation (`99.99%` singular-value energy), exogenous weather and calendar controls, and a weighted ensemble fusion strategy.

---

## Key Features & Methodology

### 1. Data Preprocessing & Feature Engineering
* **Temporal Aggregation:** Resamples 5-minute raw power demand and meteorological observations into hourly intervals (`1h`), filtering out hours with less than `75%` (`MIN_5MIN_COVERAGE = 0.75`) valid 5-minute coverage and interpolating gaps up to 3 hours.
* **Weather Variables:** Incorporates temperature (`temp`), dew point (`dwpt`), relative humidity (`rhum`), wind speed (`wspd`), atmospheric pressure (`pres`), and cyclical wind direction components (`wdir_sin`, `wdir_cos`).
* **Calendar & Holiday Encoding:** Generates cyclical Fourier encodings (`sin`/`cos`) for hour of day, day of week, and month of year, alongside weekend flags and Indian public holiday indicators (`holidays` library, Delhi subdivision fallback).

### 2. Forecasting Models
* **Hankel-DMD (24-hour & 168-hour delays):** Extracts a periodic seasonal baseline from the training series, constructs time-delay Hankel matrices on the detrended residuals, computes exact DMD modes via truncated SVD (`max_rank=30` for daily, `max_rank=80` for weekly), propagates in eigenspace, and reconstructs the forecast by adding back the seasonal baseline.
* **DMDc — Autoregressive Delay-State (24-hour & 168-hour delays):** Models state transitions with exogenous weather and calendar inputs ($x_{t+1} = Ax_t + Bu_{t+1}$). Seeded from the final actual training window and propagated autoregressively over the test horizon.
* **Weighted Ensemble Fusion:** Combines all four models using empirically tuned weights (`0.25` Hankel-DMD-24, `0.35` Hankel-DMD-168, `0.15` DMDc-24, `0.25` DMDc-168) to balance daily responsiveness with weekly rhythm stability.

---

## Dataset
* **File:** `powerdemand_5min_2021_to_2024_with_weather.csv`
* **Resolution:** 5-minute intervals aggregated to hourly time steps (`2021–2024`).
* **Evaluation Split:** Hold-out test set comprising the final **168 hours** (1 full
