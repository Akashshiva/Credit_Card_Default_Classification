# Credit Card Default Classification

A machine-learning project for predicting whether a credit-card customer may default on their payment. The repository covers data preparation, exploratory analysis, model development, and a Flask interface for serving predictions.

## Overview

The project uses the UCI credit-card default dataset and provides a complete workflow from raw data to a deployable prediction application. The web app accepts customer account and repayment attributes, applies the saved scaler, and returns a model prediction.

## Repository Structure

```text
.
├── Data/
│   ├── Raw_data/             # Source dataset
│   └── Cleaned_Data/         # Prepared data
├── Preprocessing/            # EDA and preprocessing notebook
├── Model_Building/           # Model-development notebook and artifacts
├── app/
│   ├── app.py                # Flask prediction service
│   ├── Models/               # Saved model and scaler
│   ├── templates/            # HTML interface
│   ├── static/               # Frontend styling
│   └── requirements.txt      # Application dependencies
└── preprocess.py             # Data-preparation utility
```

## Technology Stack

Python · Flask · scikit-learn · Pandas · NumPy · Matplotlib · Seaborn

## Model Inputs

The prediction interface uses account-limit, demographic, repayment-status, billing-amount, and payment-amount variables. Refer to `app/app.py` for the exact required fields and to the notebooks for the training workflow.

## Important Notes

- This is an educational risk-modeling project, not financial advice or an automated credit-decisioning system.
- Any operational use would require fairness testing, explainability, monitoring, data-governance controls, and independent validation.
