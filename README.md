# Diabetes Risk Prediction (ML)

This project predicts diabetes risk using health and lifestyle indicators.

## Models implemented
- Logistic Regression (with L1/L2 regularization)
- Linear Regression (baseline)
- Random Forest
- Feedforward Neural Network (PyTorch)

## Repo structure
- `notebooks/` — analysis notebooks
- `data/` — **not included** (place the CSV locally)
- `figures/` — saved plots (optional)

## Data
Download the **Diabetes Health Indicators** dataset from Kaggle and place the CSV at:
`data/diabetes_dataset.csv`

## How to run
```bash
pip install -r requirements.txt
jupyter notebook
```

Open the notebook and run top-to-bottom.

## Notes
- This repo contains the parts of the larger class project that I personally implemented and can fully explain end-to-end.
