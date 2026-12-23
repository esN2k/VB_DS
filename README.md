# Superstore Profit Model

Cleans the Superstore sample sales data (9,994 rows) and compares two models that predict the profit of an order line. The written report and slides are in Turkish.

Status: finished data project. The data is a public sample set, so the results say nothing about a real shop.

## Results

One train/test split with seed 42:

| Columns used | Model | MAE | RMSE | R² |
| --- | --- | --- | --- | --- |
| All | Linear regression | 94.83 | 232.56 | -0.12 |
| All | Random forest | 42.15 | 156.90 | 0.49 |
| Without city, state and postal code | Linear regression | 74.62 | 211.84 | 0.07 |
| Without city, state and postal code | Random forest | 25.98 | 116.89 | 0.72 |

Random forest did better in both cases, and leaving out the location columns improved it. These numbers come from a single split without cross-validation, so they may change with another seed.

## Running it

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m src.run_pipeline
```

This writes the cleaned data to `data/processed/` and the metrics to `reports/`. There is also a Streamlit demo:

```bash
streamlit run src/app_streamlit.py
```

## Files

- `src/preprocess.py`: cleaning and new columns
- `src/run_pipeline.py`: runs everything and saves the metrics
- `notebooks/`: loading, exploration and modelling, step by step
- `RAPOR.md`: the full report (Turkish)
