# ERCOT-Fundamentals-Spread-Forecasting
ERCOT fundamentals-based DA/RT spread forecasting using Python (Linear vs XGBoost) with KPI evaluation and hub-level insights.
🧭 Overview

This project builds a fundamentals-based predictive model to analyze and forecast the Real-Time (RT) vs Day-Ahead (DA) price spread across ERCOT hubs.
The workflow replicates how power traders and analysts evaluate market inefficiencies to identify hedging opportunities and RT volatility risk.

By merging 6 months of hourly DA and RT data, the model explores relationships between load, wind, solar, gas price, and DA/RT prices, and benchmarks:

Linear Regression — for an interpretable, fundamentals-based baseline

XGBoost — a nonlinear tree-boosting algorithm capturing cross-variable interactions

⚙️ Objectives

Clean and merge raw ERCOT-style Day-Ahead and Real-Time datasets

Engineer spread feature: Spread = RT_LMP – DA_LMP

Explore correlations between fundamentals and spreads

Benchmark Linear Regression vs XGBoost models

Evaluate predictive performance with MAE, RMSE, MAPE, and R²

Produce hub-level KPIs and regime insights for trading interpretation

| Feature             | Description                                                   |
| ------------------- | ------------------------------------------------------------- |
| `timestamp`         | Hourly datetime stamps (Mar–Sep 2025)                         |
| `hub`               | ERCOT market hubs – *HB_HOUSTON, HB_NORTH, HB_SOUTH, HB_WEST* |
| `load_MW`           | System load (MW)                                              |
| `wind_MW`           | Wind generation (MW)                                          |
| `solar_MW`          | Solar generation (MW)                                         |
| `gas_price`         | Natural gas benchmark price ($/MMBtu)                         |
| `LMP_DA` / `LMP_RT` | Locational marginal prices ($/MWh) for DA and RT markets      |
| `Spread`            | Computed as RT_LMP – DA_LMP                                   |

| Step                        | Description                                                         |
| --------------------------- | ------------------------------------------------------------------- |
| **1. Feature Selection**    | `load_MW_DA`, `wind_MW_DA`, `solar_MW_DA`, `gas_price_DA`, `LMP_DA` |
| **2. Train/Test Split**     | 80/20 chronological split (to preserve time sequence)               |
| **3. Linear Regression**    | Baseline fundamentals-based model                                   |
| **4. XGBoost**              | Nonlinear tree ensemble capturing cross-effects                     |
| **5. KPI Evaluation**       | MAE, RMSE, MAPE, R² calculated for both models                      |
| **6. Hub-Level Comparison** | Separate KPIs for Houston, North, South, and West hubs          
|
# Results

| Model             | MAE ($/MWh) | RMSE ($/MWh) | MAPE (%) | R²    |
| ----------------- | ----------- | ------------ | -------- | ----- |
| Linear Regression | ~12         | ~14          | ~270     | −0.3  |
| XGBoost           | ~10         | ~12.6        | ~260     | +0.05 |

| Hub            | MAE | RMSE | R² (XGBoost) | Notes                       |
| -------------- | --- | ---- | ------------ | --------------------------- |
| **HB_HOUSTON** | ≈9  | ≈11  | ~0.10        | Stable, gas/load driven     |
| **HB_NORTH**   | ≈10 | ≈12  | ~0.08        | Moderate volatility         |
| **HB_SOUTH**   | ≈11 | ≈13  | ~0.05        | Mild renewable impact       |
| **HB_WEST**    | ≈13 | ≈15  | ~0.03        | Highly renewables-sensitive |


Interpretation:

XGBoost modestly improved error metrics and achieved a positive R².

Spread volatility remains high — consistent with ERCOT’s real-world congestion and renewable uncertainty.

West Hub shows the largest volatility due to wind variability.

Houston Hub exhibits tighter spreads, driven by gas and load fundamentals.

🧾 Conclusion

This project demonstrates how data science and power-market fundamentals intersect to deliver actionable insights.
Even with modest R², the analysis identifies structural patterns and stress regimes that align with trader intuition — crucial for hedging strategy and RT risk assessment.

🛠 Tech Stack

Python 3.11

Libraries: Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · XGBoost

Environment: Jupyter Notebook 

🤝 About the Author

Mohamed Kenneh — Energy & Data Analyst | Market Optimization | Former Professional Athlete

Passionate about blending market fundamentals, machine learning, and strategic insight to help energy companies and traders make data-driven decisions
