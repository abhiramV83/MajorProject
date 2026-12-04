# Explainable AI-Based Human-in-the-Loop Dynamic Recidivism Risk Prediction & Intervention Monitoring System

> **Two-Stage Decision Support Prototype for Drug Courts**  
> Integrating intake baseline scoring, follow-up supervision updates, native CatBoost TreeSHAP explanations, constrained what-if simulation, and role-restricted staff review.

[![Backend Deployment](https://img.shields.io/badge/Backend-Render-2ea44f?style=for-the-badge&logo=render)](https://decesionsupportsystem.onrender.com)
[![Frontend Deployment](https://img.shields.io/badge/Frontend-Vercel-black?style=for-the-badge&logo=vercel)](https://decisionsupportsystem8.vercel.app)
[![Database](https://img.shields.io/badge/Database-Neon_Postgres-00e599?style=for-the-badge&logo=postgresql)](https://neon.tech)
[![Backend](https://img.shields.io/badge/API-FastAPI_0.115-009688?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com)
[![ML Core](https://img.shields.io/badge/ML-CatBoost_1.2.10-fbc02d?style=for-the-badge&logo=catboost)](https://catboost.ai)
[![Explainability](https://img.shields.io/badge/XAI-TreeSHAP-ff6f00?style=for-the-badge)](https://github.com/slundberg/shap)

---

## Research Paper & Figures

- **IEEE Conference Paper (PDF):** [`paper/DrugCourt_DSS_IEEE_Paper.pdf`](paper/DrugCourt_DSS_IEEE_Paper.pdf)
- **Editable Manuscript (DOCX):** [`paper/DrugCourt_DSS_IEEE_Paper.docx`](paper/DrugCourt_DSS_IEEE_Paper.docx)
- **Benchmark Figures:** [`paper/figures/`](paper/figures/)

---

## Overview

Most actuarial risk instruments score a participant once at intake using static criminal history and never adjust for behavior during supervision. Black-box risk tiers also give judges and defense counsel no clear feature breakdown or guidance on which modifiable compliance targets shift predicted risk.

This repository implements a research prototype pairing:
1. **Two-Stage CatBoost Inference:** Stage 1 intake scoring ($t_0$, 41 features) and Stage 2 dynamic supervision scoring ($t_n$, 60 features) with trajectory flags (`IMPROVING`, `STABLE`, `ALERT` using $\Delta R = p^{(n)} - p^{(n-1)}$).
2. **Exact TreeSHAP Explanations:** Log-odds additive feature attributions computed natively through CatBoost, surfacing the top 8 drivers in the UI and clinical reports.
3. **Constrained What-If Simulator:** Interactive perturbations restricted to modifiable supervision inputs (program attendances, unexcused absences, employment percentage, jobs per year, clean drug screens) while locking prior criminal history.
4. **Intervention Notes (Rule-Based or Optional LLM):** Six-domain deterministic clinical rules built in, with optional OpenAI/Groq JSON generation when API keys are configured.
5. **Human-in-the-Loop Sign-Off & PDF Reports:** Role-gated review (`ACCEPT`, `MODIFY`, `REJECT`) with mandatory notes logged to PostgreSQL/SQLite, CSV audit logs (`backend/logs/decision_log.csv`), and ReportLab court summary PDFs.

---

## System Architecture

![Four-Layer System Architecture](paper/figures/fig1_architecture.png)

```mermaid
flowchart LR
    A[Participant Record] --> B[Preprocessing & Feature Engineering]
    B -->|First assessment| C[Stage 1 Intake CatBoost<br/>41 features]
    B -->|Follow-up checkpoint| D[Stage 2 Dynamic CatBoost<br/>60 features]
    C --> E[Native TreeSHAP<br/>Top-8 Log-Odds Drivers]
    D --> E
    D --> F[Constrained What-If Simulator<br/>5 Actionable Compliance Inputs]
    E --> G[Rule Engine / Optional LLM<br/>3 Intervention Notes]
    F --> H[FastAPI + React Dashboard<br/>ACCEPT / MODIFY / REJECT + PDF]
    G --> H
```

---

## Benchmark Summary (NIJ Georgia Parole Corpus)

All primary ML benchmarks evaluate the public **National Institute of Justice (NIJ) Recidivism Forecasting Challenge** corpus ($N = 25{,}835$ Georgia parole records: $18{,}028$ development, $7{,}807$ holdout, $57.42\%$ three-year re-arrest rate).

### Stage 1 (Intake) vs. Stage 2 (Dynamic Supervision) on Holdout ($N = 7{,}807$)

| Model Track | Validation / Threshold Scope | Accuracy | ROC-AUC | F1 / Recall | FPR / FNR |
|---|---|---:|---:|---:|---:|
| **EBM (Intake, 28 feat)** | Clean internal val ($t=0.510$) | 68.31% | 0.7319 | 0.7444 / 80.35% | 47.92% / 19.65% |
| **CatBoost Challenger (41+age)** | Clean internal val ($t=0.515$) | 68.36% | 0.7357 | — | — |
| **CatBoost (Stage 1 Bundle\*)** | Holdout `eval_set` ($t=0.500$) | 68.48% | 0.7355 | 0.7492 / 82.00% | 49.76% / 18.00% |
| **CatBoost (Stage 2 Bundle\*)** | Holdout `eval_set` ($t=0.500$) | **75.39%** | **0.8221** | **0.7976 / 84.43%** | **36.79% / 15.57%** |
| **XGBoost (Secondary Dynamic)** | Clean run ($t=0.500$) | 74.67% | 0.8208 | 0.7901 / 82.66% | 36.24% / 17.34% |
| **5-Fold OOF Stack (Dynamic)** | Out-of-fold CV ($t=0.415$) | 74.55% | 0.8206 | 0.7885 / 82.46% | 36.42% / 17.54% |

*\*Early stopping in the bundled Stage 1 and Stage 2 production scripts read the holdout `eval_set`, so their metrics act as upper bounds compared with the leak-free EBM, CatBoost Challenger, XGBoost, and 5-fold OOF stack runs.*

### Nine-Architecture 80/20 Benchmark ([`all_9_models_new_metrics.csv`](ml_pipeline/all_9_models_new_metrics.csv))

Comparing 28 static intake variables against 32 features adding 4 behavioral inputs (`Program_Attendances`, `Program_UnexcusedAbsences`, `Percent_Days_Employed`, `Jobs_Per_Year`):

| Architecture | Base Acc / ROC-AUC | 4-Feature Sim Acc / ROC-AUC | Uniform Clamp $\Delta_{\text{cf}}$ |
|---|---:|---:|---:|
| **CatBoost** | **68.72% / 0.7377** | **70.60% / 0.7668** | +3.42 pp |
| **Ensemble Blend (XGB+LGB+CB)** | 68.09% / 0.7358 | 70.51% / 0.7646 | −0.86 pp |
| **Explainable Boosting Machine (EBM)** | 68.45% / 0.7373 | 70.23% / 0.7646 | −13.88 pp |
| **LightGBM** | 67.54% / 0.7251 | 69.58% / 0.7554 | −9.79 pp |
| **XGBoost** | 67.93% / 0.7350 | 69.32% / 0.7534 | +3.74 pp |
| **Logistic Regression** | 68.63% / 0.7330 | 69.52% / 0.7484 | −6.88 pp |
| **Random Forest** | 67.89% / 0.7329 | 68.45% / 0.7439 | −5.20 pp |
| **SVM (RBF, 8k fit)** | 67.89% / 0.7190 | 69.19% / 0.7410 | −4.44 pp |
| **Decision Tree** | 64.78% / 0.6939 | 65.92% / 0.7004 | −6.01 pp |

---

## Pre-Deployment Audit & Known Limitations

As documented in Section IV.E of the [IEEE paper](paper/DrugCourt_DSS_IEEE_Paper.pdf), this codebase is an **academic research prototype** and has clear blockers before any live courtroom trial:
- **Holdout Leakage in Bundled Notebooks:** Production Stage 1 and Stage 2 CatBoost bundles passed the holdout split to `eval_set` early stopping.
- **Protected Attributes & Proxies in NIJ Scripts:** `Gender`, `Race`, `Residence_PUMA`, and `Gang_Affiliated` remain in the bundled NIJ scripts; both stages need retraining without demographic or proxy features.
- **Static Aggregate Rows & Contamination:** NIJ stores one flat 3-year summary row per person without repeated hearing dates, so late infraction counts can overlap with re-arrests inside the three-year window.
- **Uncalibrated Probability Tiers & Pending NIJ Fairness Audit:** `0.35` and `0.65` risk tier cutoffs lack formal calibration curves on the main CatBoost bundles. Current fairness outputs (`DI` in `[0.997, 1.145]` via `/api/model/fairness`) run on synthetic demo data (`race`/`ethnicity` withheld during training); full Race/Gender audits on the 7,807 NIJ holdout cases remain open work.
- **Cloud LLM Privacy Exposure:** Configuring external `OPENAI_API_KEY` or `GROQ_API_KEY` sends record attributes off-site in JSON; leave both empty in regulated settings so only the local rule engine runs.

---

## Tech Stack

- **Frontend:** React 19, Vite 8, Tailwind CSS 4, Recharts 3, Axios, React Router 7, Lucide Icons
- **Backend:** FastAPI 0.115, Uvicorn, SQLAlchemy 2, Pydantic 2, ReportLab 4, Python 3.11+
- **Auth & Persistence:** PBKDF2-SHA256 password hashing (`passlib`), HS256 JWT (`python-jose`), PostgreSQL (Neon) / local SQLite (`drugcourt_dev.db`), CSV log (`backend/logs/decision_log.csv`)
- **ML & Explainability:** CatBoost 1.2.10, SHAP (`TreeExplainer`), Scikit-learn 1.6, LightGBM, XGBoost, InterpretML

---

## Repository Structure

```text
MajorProject/
├── backend/
│   ├── app/
│   │   ├── ai/                 # Deterministic 6-domain recommender + optional OpenAI/Groq client
│   │   ├── auth/               # PBKDF2-SHA256 hashing & HS256 JWT role guards
│   │   ├── database/           # SQLAlchemy engine & session setup
│   │   ├── ml/                 # Model loaders & inference pipelines
│   │   ├── models/             # ORM tables (users, participants, assessments, audit_logs, risk_trajectories, etc.)
│   │   ├── routers/            # API routes (/api/auth, /participants, /assessments, /interventions, /audit-logs, /model, /reports, /users)
│   │   ├── schemas/            # Pydantic validation schemas
│   │   ├── services/           # ReportLab PDF court summary generator
│   │   └── xai/                # CatBoost TreeSHAP attribution service
│   ├── logs/                   # Append-only simulation & review CSV log
│   ├── seed_demo_data.py       # Demo database seeding script
│   └── requirements.txt        # Backend runtime Python dependencies
├── frontend/
│   ├── src/
│   │   ├── components/         # UI components, RiskBadge, Sidebar, ProtectedRoute
│   │   ├── context/            # Auth, Sidebar, and Theme providers
│   │   ├── pages/              # Dashboard, Participants, Assessment Detail, Fairness Audit, Model Card, Audit Logs
│   │   └── services/           # Axios API client & offline mock fallback
│   ├── scripts/                # Mobile & theme verification Playwright scripts
│   ├── package.json            # Node dependencies & Vite scripts
│   └── vercel.json             # Vercel SPA routing & security headers
├── ml_pipeline/                # NIJ experiments, notebooks, CatBoost/EBM/XGBoost/LGBM benchmarks & CSV results
├── models/                     # Serialized demo & champion model artifacts (.pkl) and training_results.json
├── data/                       # Synthetic participant demo dataset & feature dictionary
├── paper/                      # IEEE conference paper (PDF, DOCX) and publication figures
├── scripts/                    # Data seeding & model training helper scripts
├── render.yaml                 # Render backend deployment manifest
└── requirements.txt            # Full workspace ML + backend dependencies
```

---

## API Overview & Role Permissions

Authenticated endpoints require `Authorization: Bearer <token>`. User roles defined in `UserRole` are `ADMIN`, `JUDGE`, `CASE_MANAGER`, `TREATMENT_PROVIDER`, and `PROBATION_OFFICER`.

| Domain | Endpoints | Role Access Notes |
|---|---|---|
| **Auth** | `POST /api/auth/login`, `GET /api/auth/me`, `POST /api/auth/register` | Registration restricted to `ADMIN` |
| **Participants** | `GET/POST /api/participants`, `GET/PUT /api/participants/{id}`, `GET /api/participants/{id}/trajectory`, `GET/POST /api/participants/{id}/notes` | Authenticated staff roles |
| **Assessments** | `POST /api/assessments`, `POST /api/assessments/{id}/predict`, `POST /api/assessments/{id}/simulate`, `GET /api/assessments/{id}/shap`, `POST /api/assessments/{id}/review` | Review submission restricted to `JUDGE`, `CASE_MANAGER`, and `ADMIN` |
| **Interventions** | `GET/POST /api/interventions`, `PUT /api/interventions/{intervention_id}` | Authenticated staff roles |
| **Model & Fairness** | `GET /api/model/performance`, `GET /api/model/global-explanations`, `GET /api/model/fairness`, `GET /api/model/version` | Authenticated staff roles (synthetic demo models) |
| **Audit & Reports** | `GET /api/audit-logs`, `GET /api/reports/{assessment_id}/pdf`, `GET /api/reports/summary`, `GET /api/reports/health` | `GET /api/audit-logs` restricted to `ADMIN` and `JUDGE` |
| **Users** | `GET /api/users`, `GET /api/users/me`, `GET /api/users/dashboard/stats`, `GET/PUT /api/users/{user_id}` | User listing & global account edits restricted to `ADMIN` |

---

## Local Setup

### Prerequisites
- Python `3.11+`
- Node.js `18+` (recommended `20+`)
- PostgreSQL `15+` or local SQLite (default in `backend/.env.example`)

### 1. Clone & Configure Backend

```bash
git clone https://github.com/abhiramV83/MajorProject.git
cd MajorProject/backend

python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

Copy `backend/.env.example` to `backend/.env` and update values as needed (leave `OPENAI_API_KEY` and `GROQ_API_KEY` blank to keep recommendations strictly on local rules):

```env
DATABASE_URL=sqlite:///drugcourt_dev.db
SECRET_KEY=replace-with-32-char-random-secret-key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=480
ENVIRONMENT=development
CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

Seed demo data and start the API server:

```bash
python seed_demo_data.py
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

### 2. Configure & Run Frontend

In a second terminal from `MajorProject/frontend`:

```bash
npm install
npm run dev
```

Open `http://localhost:5173`. Vite proxies `/api/*` requests to `http://127.0.0.1:8000` automatically during local development.

For LAN testing on a mobile device, start Vite with `npx vite --host 0.0.0.0 --port 5173` and browse to `http://<YOUR_PC_LAN_IP>:5173`. Run `npm run build` to create a production bundle, or `npm run check:mobile` and `npm run lint` to run frontend checks.

### Seeded Demo Accounts (`seed_demo_users`)

| Role | Email | Password |
|---|---|---|
| `ADMIN` | `admin@drugcourt.gov` | `admin123` |
| `JUDGE` | `judge@drugcourt.gov` | `judge123` |
| `CASE_MANAGER` | `casemanager@drugcourt.gov` | `case123` |
| `PROBATION_OFFICER` | `officer@drugcourt.gov` | `officer123` |

*(For development and demonstration use only; change default credentials and set a 32+ character `SECRET_KEY` when `ENVIRONMENT=production`.)*

---

## Cloud Deployment

- **Backend (Render):** [`render.yaml`](render.yaml) builds `backend/requirements.txt`, starts `uvicorn app.main:app --host 0.0.0.0 --port $PORT`, and exposes `/api/health`. Set `DATABASE_URL` (Neon PostgreSQL) and `CORS_ORIGINS` in the Render dashboard.
- **Frontend (Vercel):** Point Vercel Root Directory to `frontend` ([`frontend/vercel.json`](frontend/vercel.json) configures SPA rewrites and security headers) and set `VITE_API_URL` to your Render API base URL.

---

## Team & Attribution

**Dept. of CSM, KITS Warangal**, Telangana, India:

| Role | Name | Email |
|---|---|---|
| Project Guide | **Sri. H. Bunny Charles** | `charles.hechhula@hotmail.com` |
| Team Member | **Lakavath Ranjani** | `lakavathranjani9502@gmail.com` |
| Team Member | **Masadi Hansika Rao** | `hansikamasadi@gmail.com` |
| Team Member | **Veludandi Abhiram** | `abhiramv1026@gmail.com` |
| Team Member | **Siribadri Veda Vyshnavi** | `vedavaishnavi1708@gmail.com` |

### Citation

If you reference this project or its methodology in academic work, please cite:

```bibtex
@misc{charles2026drugcourt_dss,
  author       = {Charles, H. Bunny and Ranjani, Lakavath and
                  Rao, Masadi Hansika and Abhiram, Veludandi and
                  Vyshnavi, Siribadri Veda},
  title        = {{Explainable AI-Based Human-in-the-Loop Dynamic
                  Recidivism Risk Prediction & Intervention
                  Monitoring System}},
  year         = {2026},
  institution  = {Dept. of CSM, KITS Warangal},
  howpublished = {\url{https://github.com/abhiramV83/MajorProject}}
}
```
