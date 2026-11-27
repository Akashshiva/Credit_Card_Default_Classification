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

## Getting Started

### Prerequisites

- Python 3.9 or later
- pip

### Installation

```bash
git clone https://github.com/Akashshiva/Credit_Card_Default_Classification.git
cd Credit_Card_Default_Classification/app
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
```

### Run the Application

From the `app/` directory:

```bash
python app.py
```

The service runs on port `8080` by default. Open `http://localhost:8080` in a browser and submit the requested account details.

## Model Inputs

The prediction interface uses account-limit, demographic, repayment-status, billing-amount, and payment-amount variables. Refer to `app/app.py` for the exact required fields and to the notebooks for the training workflow.

## Important Notes

- This is an educational risk-modeling project, not financial advice or an automated credit-decisioning system.
- Any operational use would require fairness testing, explainability, monitoring, data-governance controls, and independent validation.

## License

No license has been specified. Add a license before using or distributing this project beyond personal or educational purposes.
