# 🧬 VaxGuard AI — Vaccine Adverse Reaction Predictor
### College Machine Learning Project · Upgraded Edition

---

## 📌 Project Overview

A full-stack ML web application that predicts the likelihood of **adverse reactions to vaccines** using patient clinical data. Includes a Python ML backend, Flask REST API, and a multi-tab interactive web dashboard.

---

## 🗂 Project Structure

```
vaccine_project/
├── model/
│   ├── train_model.py          # ML pipeline — 10k samples, 14 features, 5 models
│   └── artifacts/              # Auto-generated after training
│       ├── model.pkl           # Best trained model (Gradient Boosting)
│       ├── scaler.pkl          # StandardScaler
│       ├── encoders.pkl        # LabelEncoders
│       ├── metrics.pkl         # All 5 model metrics
│       ├── feature_importance.pkl
│       ├── dataset_stats.pkl
│       ├── age_dist.pkl
│       ├── vacc_rate.pkl
│       ├── encoder_classes.json
│       └── dataset.csv         # Full 10,000 row dataset
├── backend/
│   └── app.py                  # Flask REST API (5 endpoints)
├── frontend/
│   └── index.html              # Full multi-tab web dashboard
└── README.md
```

---

## 🚀 Quick Start

```bash
# 1. Install dependencies
pip install flask scikit-learn pandas numpy

# 2. Train the models (generates 10k dataset + all artifacts)
cd model
python train_model.py

# 3. Start the API server
cd ../backend
python app.py
# → Running at http://localhost:5000

# 4. Open frontend in browser
open ../frontend/index.html
```

---

## 🤖 ML Models Compared

| Model | Accuracy | F1 Score | AUC-ROC | Cross-Val |
|-------|----------|----------|---------|-----------|
| **Gradient Boosting** ⭐ | 67.5% | 33.5% | 64.3% | 66.3±0.5% |
| Logistic Regression | 68.5% | 19.4% | 65.1% | 67.1±0.5% |
| Random Forest | 67.0% | 25.7% | 64.8% | 67.1±0.4% |
| Decision Tree | 65.9% | 32.6% | 59.6% | 64.0±0.9% |
| K-Nearest Neighbors | 65.3% | 27.7% | 59.7% | 64.5±0.4% |

> **Best model selected by F1 Score** (handles class imbalance better than accuracy alone)

---

## 📊 Dataset — 10,000 Samples · 14 Features

| Feature | Type | Values |
|---------|------|--------|
| Age | Numeric | 1–90 years |
| Gender | Categorical | Male / Female / Other |
| BMI | Numeric | 14–50 kg/m² |
| Blood Group | Categorical | A+, A-, B+, B-, AB+, AB-, O+, O- |
| Vaccine Type | Categorical | 14 vaccine types |
| Dose Number | Ordinal | 1st / 2nd / 3rd |
| Allergy | Categorical | 8 types (None, Penicillin, Latex, Egg…) |
| Medical History | Categorical | 14 conditions (None, Diabetes, Cancer…) |
| Previous Reaction | Binary | Yes / No |
| Immunocompromised | Binary | Yes / No |
| Smoking Status | Binary | Smoker / Non-smoker |
| Alcohol Use | Binary | Regular / None |
| No. of Medications | Numeric | 0–12 |
| Travel History | Binary | Recent international travel |
| **adverse_reaction** | **Binary (Target)** | **0 = No, 1 = Yes** |

---

## 🔌 REST API — 5 Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `GET /options` | GET | Dropdown values for all fields |
| `GET /model-info` | GET | Metrics, feature importance, age dist, vaccine rates |
| `POST /predict` | POST | Run prediction on patient data |
| `GET /history` | GET | Recent prediction log (last 20) |
| `GET /dataset-sample` | GET | First 10 rows of dataset |

### POST /predict — Request Body
```json
{
  "age": 45,
  "gender": "Female",
  "bmi": 28.5,
  "blood_group": "O+",
  "vaccine_type": "COVID-19 mRNA",
  "dose_number": 1,
  "allergy": "Penicillin",
  "medical_history": "Diabetes Type 2",
  "previous_reaction": 1,
  "immunocompromised": 0,
  "smoking_status": 0,
  "alcohol_use": 0,
  "num_medications": 3,
  "travel_history": 0
}
```

### POST /predict — Response
```json
{
  "adverse_reaction": true,
  "risk_percent": 74.2,
  "safe_percent": 25.8,
  "risk_level": "High",
  "risk_color": "red",
  "advice": "High risk detected. Specialist consultation strongly advised...",
  "risk_factors": [
    {"label": "Prior adverse vaccine reaction", "weight": "high"},
    {"label": "Allergy: Penicillin", "weight": "high"},
    {"label": "Condition: Diabetes Type 2", "weight": "medium"}
  ],
  "protective_factors": ["Non-smoker"],
  "model_used": "Gradient Boosting",
  "confidence": 79.3
}
```

---

## 🖥 Web Dashboard — 4 Tabs

| Tab | Features |
|-----|---------|
| **🔬 Predict** | 14-field patient form, animated risk gauge, probability bars, risk/protective factors |
| **📊 Analytics** | Confusion matrix, Precision/Recall/F1, age distribution chart, vaccine risk profiles, full model comparison table |
| **🕓 History** | Session prediction log with timestamps |
| **🗃 Dataset** | Live preview of dataset.csv first 10 rows |

---

## 🛠 Tech Stack

- **Python 3** — Core language
- **Scikit-learn** — All ML models + preprocessing
- **Pandas / NumPy** — Data generation & processing
- **Flask** — REST API server
- **HTML5 / CSS3 / JavaScript** — Frontend (no framework, pure JS)
- **Google Fonts** — Space Grotesk + DM Serif Display

---

## ⚠ Disclaimer
Educational college ML project only. Not a medical diagnostic tool.
