# AQ Prediction System

### Exploring the Adversity Quotient (AQ) of Adolescents: A Behavioural Pattern Analysis

A full-stack machine-learning web app that predicts an adolescent's **Adversity Quotient (AQ)**, a measure of how well a person responds to and deals with adversity, from a short 10-question questionnaire. It explains each prediction with **SHAP** and gives personalised recommendations for improvement.

---

## ✨ Features
- 📝 **10-question Likert-scale questionnaire** (1–5)
- 🧭 **CORE dimension scoring**: Control, Ownership, Reach and Endurance
- 🤖 **Five ML classifiers run in parallel**: Random Forest, XGBoost, Logistic Regression, SVM and Decision Tree
- 🏆 **Automatic best-model selection** at runtime (accuracy → F1 → AUC-ROC → CV mean → CV stability)
- 🎯 **AQ category prediction**: **Low / Medium / High**, with model confidence
- 🔍 **Explainability**: global feature importance and per-prediction SHAP charts
- 📉 **Weak-dimension detection** with personalised improvement recommendations
- 🎓 **Academic performance profile** derived from CORE scores
- 📊 **Model comparison dashboard** with all evaluation metrics
- 🌙 Dark mode, plus CSV logging of predictions

---

## 📈 Model Performance
Measured on a held-out 20% test set, plus 5-fold cross-validation:

| Model | Accuracy | F1 (weighted) | AUC-ROC | CV Mean |
|---|---|---|---|---|
| **Random Forest** | **95.83%** | **95.19%** | 97.54% | 91.49% |
| **XGBoost** | **95.83%** | **95.19%** | **98.77%** | 91.41% |
| Logistic Regression | 91.67% | 91.67% | 98.77% | **92.25%** |
| SVM | 91.30% | 91.30% | 98.71% | 91.23% |
| Decision Tree | 79.17% | 83.47% | 90.34% | 79.35% |

**Top predictive factors (SHAP):** learning from mistakes, control under pressure, confidence across subjects, and recovery from disappointment.

---

## 🛠 Tech Stack
| Layer | Technology |
|---|---|
| Frontend | React 18, Vite |
| Backend | FastAPI, Uvicorn, Pydantic |
| ML | scikit-learn, XGBoost, SHAP, NumPy, pandas, joblib |
| Notebooks | Jupyter, Matplotlib, Seaborn |

---

## 📡 API Endpoints
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Backend status and number of loaded models |
| `POST` | `/predict` | Predict AQ category from the 10 answers (`Q1`–`Q10`) |
| `GET` | `/model-comparison` | Evaluation metrics for all models |
| `GET` | `/feature-importance` | Global SHAP feature importance |
| `GET` | `/core-dimensions` | Information about the CORE dimensions |

---

## 🚀 Getting Started

### Backend
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```
API docs: **http://localhost:8000/docs**

### Frontend
```bash
cd frontend
npm install
npm run dev
```
App: **http://localhost:5173**

### Retraining the models
Run the notebooks in `notebooks/`. Each one loads the dataset from `backend/data/`, trains the model on a stratified 80/20 split, evaluates it, and saves the model, scaler and SHAP explainer to `backend/ml_models/<model_name>/`.

---

## 📁 Project Structure
```
Mini_project/
├── backend/
│   ├── main.py               # FastAPI app + model registry
│   ├── router/               # predict, models, features, dimensions, health
│   ├── utils/                # CSV prediction logger
│   ├── ml_models/            # Trained models, scalers, SHAP explainers, metrics
│   └── data/                 # AQ questionnaire dataset
├── frontend/                 # React + Vite UI
├── notebooks/                # Training notebooks for each model
└── PROJECT_DOCUMENTATION.md  # Detailed technical documentation
```

For full details on the dataset, CORE framework, SHAP, the prediction pipeline and recommendations, see **[PROJECT_DOCUMENTATION.md](PROJECT_DOCUMENTATION.md)**.

---

👤 **Author:** [Prasad A M](https://github.com/am-prasad)
