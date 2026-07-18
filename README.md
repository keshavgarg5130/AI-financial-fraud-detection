# AI-Powered Financial Fraud Detection System

An end-to-end fraud detection solution that generates synthetic transaction data, performs feature engineering, trains an ensemble machine learning model, and exposes a REST API for real-time fraud scoring.

---

## Overview

The system detects fraudulent transactions by combining supervised and unsupervised machine learning techniques. It can identify both known fraud patterns from historical data and previously unseen suspicious behavior.

### Ensemble Model

The prediction engine combines two models:

- **RandomForestClassifier (70% contribution)**  
  A supervised model trained on labeled transaction data to recognize established fraud patterns such as:
  - Card testing
  - Account takeover
  - High-frequency spending
  - Geographic anomalies

- **IsolationForest (30% contribution)**  
  An unsupervised anomaly detection model that identifies transactions that significantly differ from normal user behavior, making it effective against new or evolving fraud strategies.

---

## Engineered Features

The model uses several transaction and behavioral features, including:

- Transaction amount
- Time of transaction (hour)
- Day of the week
- Night-time transaction indicator
- User-specific spending baseline (z-score compared with historical spending)
- Transaction velocity (number of transactions within the previous 1 hour and 24 hours)
- Foreign transaction indicator
- Distance from the user's home location
- Known vs. unknown device
- Merchant category risk

To improve explainability, every prediction includes a list of human-readable risk factors, such as:

- Unrecognized device
- High transaction velocity
- Foreign transaction
- Large deviation from normal spending

This allows analysts to understand why a transaction was flagged instead of receiving only a risk score.

---

## Model Performance

Performance on the included synthetic evaluation dataset:

| Metric | Random Forest | Ensemble Model |
|---------|--------------:|---------------:|
| ROC-AUC | 0.999 | 0.999 |
| PR-AUC | 0.982 | 0.983 |
| Fraud Precision | 0.834 | 0.840 |
| Fraud Recall | 0.980 | 0.982 |

Using the automatically selected operating threshold (maximum F1 score), both precision and recall are approximately **93–95%**.

---

## Project Structure

```text
fraud_detection/
├── data/
│   ├── generate_data.py      # Generates synthetic transaction data
│   └── transactions.csv      # Dataset (85k transactions, ~2.4% fraud)
├── src/
│   ├── features.py           # Feature engineering logic
│   ├── train.py              # Model training pipeline
│   └── predict.py            # Real-time FraudDetector implementation
├── models/                   # Saved model artifacts (.joblib)
├── app.py                    # Flask REST API
├── streamlit_app.py          # Interactive Streamlit dashboard
└── requirements.txt
```

---

# Installation

Install all required dependencies:

```bash
pip install -r requirements.txt
```

---

# Usage

## 1. Generate the Dataset (Optional)

A sample dataset is already included. To generate a new one:

```bash
python3 data/generate_data.py
```

---

## 2. Train the Models

Run the training pipeline:

```bash
python3 -m src.train
```

The script evaluates model performance and stores the trained models inside the `models/` directory.

---

## 3. Score Transactions in Python

Example:

```python
from src.predict import FraudDetector

detector = FraudDetector()

result = detector.score_transaction({
    "user_id": 12345,
    "timestamp": "2026-03-20 02:45:00",
    "amount": 1875.50,
    "merchant_category": "jewelry",
    "country": "VN",
    "is_foreign": 1,
    "device_known": 0,
    "distance_from_home_km": 7500.0,
})

print(result)
```

Example output:

```python
{
    'fraud_score': 0.939,
    'decision': 'BLOCK / REVIEW',
    'risk_reasons': [
        'Foreign / unusual country transaction',
        ...
    ]
}
```

### Note

For the most accurate predictions, provide a `user_history` DataFrame containing previous transactions for the same user. This enables the model to calculate personalized spending behavior and transaction velocity. If no history is available, the system falls back to a conservative "cold start" prediction.

---

## 4. Launch the Streamlit Dashboard

Start the web interface with:

```bash
streamlit run streamlit_app.py
```

The application provides three main sections:

### Single Transaction

- Enter transaction details through a form
- View a fraud score gauge
- Receive a decision (Approve, Step-Up Authentication, or Block)
- Inspect detected risk factors

### Batch Scoring

- Upload a CSV containing multiple transactions
- Score all transactions simultaneously
- Visualize fraud score distributions
- Export results as a CSV file

### Dashboard

Explore dataset-level analytics including:

- Fraud rate by merchant category
- Fraud rate by country
- Transaction amount distributions
- Fraud activity by hour of day

---

## 5. Run the REST API

Start the Flask server:

```bash
python3 app.py
```

### Score a Single Transaction

```bash
curl -X POST http://localhost:5000/score \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": 12345,
    "timestamp": "2026-03-20 02:45:00",
    "amount": 1875.50,
    "merchant_category": "jewelry",
    "country": "VN",
    "is_foreign": 1,
    "device_known": 0,
    "distance_from_home_km": 7500.0
  }'
```

### Score Multiple Transactions

```bash
curl -X POST http://localhost:5000/score/batch \
  -H "Content-Type: application/json" \
  -d '{"transactions": [{...}, {...}]}'
```

The API returns one of the following decisions:

- **APPROVE** — Low fraud probability
- **STEP-UP AUTHENTICATION** — Medium risk; request additional verification such as OTP or biometrics
- **BLOCK / REVIEW** — High fraud probability; block or send for manual investigation

---

# Production Improvements

The project can be extended in several ways for production deployment:

### Replace Synthetic Data

Substitute `data/transactions.csv` with anonymized production transaction logs or modify `features.py` to match your existing data schema.

### Real-Time Streaming

Instead of REST-based scoring, integrate `FraudDetector.score_transaction()` with Kafka, Amazon Kinesis, or another event streaming platform to process transactions in real time.

### Model Monitoring

Track prediction quality, monitor data drift, and periodically retrain the models using the training pipeline as fraud patterns evolve.

### Improved Explainability

Integrate SHAP values to provide feature-level explanations alongside the existing rule-based risk reasons.

### Persistent User Profiles

Maintain rolling user statistics (average spending, trusted devices, home location, etc.) inside a feature store such as Redis instead of recalculating them from historical data for every request.