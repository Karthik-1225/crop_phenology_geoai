# Early Crop Stress & Yield Anomaly Detector (GeoAI)

Multi-season dekadal crop phenology and yield anomaly forecasting pipeline built in Python and Google Colab for precision agriculture and GeoAI workflows.

## Key Highlights
- **Leak-Free Historical Baselines:** Seasonal mean and standard deviation computed strictly on prior seasons (`2021-22` to `2024-25`) per `crop_type` and `dekad`.
- **Trajectory & Z-Score Features:** Parcel-level anomalies, z-scores, cumulative deficits, and 2-dekad growth slopes across `ndvi`, `ndmi`, `soil_moisture`, `rainfall_mm`, and `temp_c`.
- **Early Stress & Root-Cause Attribution:** Flags early-season stress up to dekad `8` (`11 / 12` parcels flagged in `2025-26`) and distinguishes **Moisture Deficit Stress** from **Canopy Phenology Anomaly**.
- **Yield Anomaly Backtesting:** `GradientBoostingRegressor` trained on pre-cutoff features and evaluated on held-out season `2025-26` (**MAE:** `3.03%`, **R²:** `0.822`), with `soil_moisture_anom` (`0.269`) as the top driver.

## Repository Contents
- `crop_phenology_geoai.ipynb` — End-to-end Google Colab pipeline (baselines, feature engineering, stress classification, yield backtest, and phenology visualizations)
- `early_stress_alerts_2025-26.csv` — Earliest parcel-level stress alerts, severity scores, and root-cause explanations
- `yield_backtest_2025-26.csv` — Actual vs. predicted yield anomalies and absolute errors for `2025-26`
- `feature_importance.csv` — Feature importance rankings from the `GradientBoostingRegressor` model
