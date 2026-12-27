# PM2.5 Air Quality Prediction Pipeline

An end-to-end environmental machine learning pipeline to estimate surface-level PM2.5 concentrations by integrating satellite aerosol observations, meteorological reanalysis data, and ground-station measurements.

## Data Sources
* **Satellite AOD:** MODIS (`MCD19A2_GRANULES`) via Google Earth Engine
* **Meteorological Reanalysis:** ECMWF ERA5-Land (`ERA5_LAND/HOURLY`)
* **Ground Truth:** Central Pollution Control Board (CPCB) monitoring station data (2025)

## Methodology
1. **Data Extraction & Preprocessing:** Extracted spatiotemporal satellite and meteorological features, handled missing values, and aligned timestamps with CPCB ground-station readings.
2. **Feature Engineering:** Combined Aerosol Optical Depth (AOD) with key meteorological variables (temperature, humidity, wind components, boundary layer parameters).
3. **Modeling & Evaluation:** Trained and compared three regression models:
   * Multiple Linear Regression (Baseline)
   * Lasso Regression (L1 Regularization & Feature Selection)
   * Random Forest Regressor (Non-linear Ensemble)

## Results
| Model | RMSE (µg/m³) | R² Score |
| :--- | :---: | :---: |
| Multiple Linear Regression | *[Add value]* | *[Add value]* |
| Lasso Regression | *[Add value]* | *[Add value]* |
| Random Forest Regressor | *[Add value]* | *[Add value]* |

## Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib
* **Platforms:** Google Colab, Google Earth Engine

## How to Run
1. Open the `.ipynb` notebook in **Google Colab**.
2. Authenticate your Google Earth Engine account when prompted.
3. Run all cells sequentially to reproduce preprocessing, model training, and evaluation plots.
