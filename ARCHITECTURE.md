# SENTINEL AI Architecture

## 1. Overview

```
┌────────────────────────────── Docker network: sentinel-net ──────────────────────────────┐
│                                                                                          │
│   Browser                 frontend container                 backend container           │
│  (localhost:5173) ──────▶  nginx :5173                 ┌───▶  FastAPI :8000              │
│                            ├─ serves React build       │       ├─ routes (api/)          │
│                            └─ /api/*, /health ─────────┘       ├─ schemas (validation)   │
│                               proxied to backend:8000          ├─ services (risk, model) │
│                                                                └─ SQLAlchemy ─▶ SQLite   │
│                                                                                          │
└───────────────────────────────────────────────────────────────┬───────────────┬──────────┘
                                                                │               │
                                                      volume sentinel-db   volume sentinel-ml
                                                      (/data/sentinel.db)  (/app/storage: dataset,
                                                                            model.joblib, metrics)
```

## 2. Layers of the backend

| Layer | Folder | Responsibility |
|---|---|---|
| API | `app/api/routes.py` | HTTP endpoints, query parameters, status codes |
| Schemas | `app/schemas/` | Validate input, shape output (Pydantic) |
| Services | `app/services/` | `risk.py` rules, `predictor.py` model use, `dashboard.py` statistics, `model_store.py` loads the model once |
| Database | `app/database/`, `app/models/` | SQLAlchemy engine, the `predictions` table |
| ML | `ml/` | Dataset generator, EDA, training, evaluation (also used at runtime for the shared feature code) |

`risk.py` and `predictor.py` do not depend on the web framework, so they can be tested alone.

## 3. Data flow of one prediction

1. React form -> `POST /api/predict` (relative URL).
2. nginx forwards to `backend:8000`.
3. `PredictionRequest` validates ranges and rules; errors return HTTP 422.
4. `predictor.predict()` runs the saved Joblib pipeline (feature engineering -> scaling and encoding -> Random Forest) and returns a probability.
5. `risk.py` converts it to YES/NO, LOW/MEDIUM/HIGH, health score, advice.
6. Sensor contributions are computed by replacing one sensor at a time with its training median.
7. The row is saved to SQLite and returned as JSON; the UI draws the result.

## 4. Where every dashboard number comes from

| UI element | Source |
|---|---|
| Totals, healthy / risk counts, average health, activity, distribution, recent list, history | SQLite `predictions` table |
| Model metrics, confusion matrix, ROC, probability distribution, feature importance, model comparison | `metrics.json` written by `train_model.py` |
| Dataset size, failure rate, missing values | `dataset_info.json`, `eda_summary.json` |
| Sample buttons | Rows from the held-out `test_set.csv` |

There are no hard-coded statistics. With an empty database the dashboard shows zeros and an empty state.

## 5. ML pipeline

```
dataset CSV -> EDA -> stratified split (80/20)
   train: 5-fold CV for Logistic Regression and Random Forest
          -> choose by F2 (recall weighted) -> tune alert threshold on CV predictions
   fit winner on train -> evaluate ONCE on test -> permutation importance
   save: model.joblib (whole pipeline), model_metadata.json, metrics.json, test_set.csv
```

Leakage controls: label drawn randomly from risk probability; no label-derived feature; test set untouched until the final evaluation; threshold and model chosen on training data only; preprocessing lives inside the pipeline so it is fitted on training data only.

## 6. Docker design

| Concern | Choice |
|---|---|
| Images | `sentinel-ai-backend` (python:3.12-slim, 2 stages), `sentinel-ai-frontend` (node build then nginx, 2 stages) |
| Ports | 5173 frontend, 8000 backend |
| Networking | One bridge network; nginx resolves `backend` through Docker DNS |
| Persistence | `sentinel-db` for SQLite, `sentinel-ml` for dataset and model |
| Configuration | Environment variables in `docker-compose.yml`, overridable through `.env` |
| Health | Backend `/health` returns 503 unless the database and model are ready; frontend checks nginx; frontend waits for backend health |
| Restart | `unless-stopped` |
| Security | Backend runs as a non-root user |
| First start | Entrypoint trains the model if the volume has none |

## 7. Design decisions

- **Relative `/api` URLs + nginx proxy** avoid CORS problems and keep the backend address out of the browser code.
- **Model trained on first start, stored on a volume** keeps the image small and lets you retrain without rebuilding.
- **Recall-oriented threshold** because a missed failure is more expensive than a false alarm.
- **Risk thresholds tied to the tuned alert threshold** so "failure: YES" and "HIGH risk" always agree.
