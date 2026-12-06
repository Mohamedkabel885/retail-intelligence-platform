# Retail Intelligence Platform

Enterprise retail intelligence and AI analytics dashboard built with Python and Streamlit.

## Features

- Interactive sales analytics dashboard built with Streamlit and Plotly
- Machine learning with scikit-learn: Random Forest and Gradient Boosting for forecasting, Isolation Forest for anomaly detection
- Automated PDF report generation with ReportLab, with email delivery
- SQLite-backed storage with pandas/NumPy data processing

## Data

Sample retail datasets live in `data/`: `sales.csv`, `stores.csv` and `features.csv`.

## Run Locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Project Structure

- `app.py` - the Streamlit application
- `src/data_processing.py` - data preparation and feature engineering
- `data/` - sample datasets
