# RiskLens AI – Fraud & Scam Detection Platform

RiskLens AI is a real-time fraud and scam detection system that uses machine learning and rule-based analysis to evaluate transaction risk across digital payments, fintech platforms, and Web3 ecosystems. It analyzes factors such as transaction amount, location, token type, and behavioral signals to deliver fast, explainable, and actionable risk predictions.

Built with a modern full-stack architecture, the platform supports both on-demand transaction analysis and live threat monitoring for proactive fraud prevention.

---

## Key Features

* **Hybrid Risk Engine**
  Combines machine learning probability scoring with deterministic rules for higher accuracy and reliability.

* **Explainable Risk Analysis**
  Provides clear breakdowns of contributing risk factors behind every prediction.

* **Real-Time Threat Streaming**
  Live WebSocket transaction feed with continuous risk updates.

* **Dynamic Risk Scoring (0–100)**
  Scores normalized into Normal, Suspicious, and Fraud classifications.

* **Interactive Dashboard**
  Modern UI with live threat tables and risk visualizations.

---

## How It Works

1. Transaction data is received via REST API or WebSocket.
2. Features like amount, location, and behavioral signals are extracted.
3. A trained ML model predicts fraud probability.
4. A rule-based engine refines the score.
5. Final risk score, label, and explanation are returned.

---

## Tech Stack

**Frontend**

* React + TypeScript
* Tailwind CSS
* WebSockets

**Backend**

* FastAPI
* Python
* Scikit-learn
* Real-time streaming APIs

---

## Project Structure

```
backend/    → ML models, APIs, risk engine  
frontend/   → Dashboard UI  
```

---

## Use Cases

* Digital payment fraud detection
* Scam token identification
* Wallet transaction monitoring
* Fintech risk analysis

---

## License

This project is licensed under the MIT License.
