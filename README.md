# Explainable AI-Based Human-in-the-Loop Dynamic Recidivism Risk Prediction & Intervention Monitoring System

> **A Clinical Decision Support System (DSS) for Problem-Solving Drug Courts**  
> *Integrating Longitudinal Supervision Checkpoints, TreeSHAP Algorithmic Explainability, Counterfactual Intervention Simulation, and Full Auditability.*

[![Production Deployment](https://img.shields.io/badge/Deployment-Live-2ea44f?style=for-the-badge&logo=render)](https://decesionsupportsystem.onrender.com)
[![Frontend-Vercel](https://img.shields.io/badge/Frontend-Vercel-black?style=for-the-badge&logo=vercel)](https://decisionsupportsystem8.vercel.app)
[![Database-Neon-PostgreSQL](https://img.shields.io/badge/Database-Neon_Postgres-00e599?style=for-the-badge&logo=postgresql)](https://neon.tech)
[![Python-FastAPI](https://img.shields.io/badge/Backend-FastAPI_0.115-009688?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com)
[![Machine-Learning-CatBoost](https://img.shields.io/badge/ML_Engine-CatBoost_1.2.10-fbc02d?style=for-the-badge&logo=catboost)](https://catboost.ai)
[![Explainability-TreeSHAP](https://img.shields.io/badge/XAI-TreeSHAP-ff6f00?style=for-the-badge)](https://github.com/slundberg/shap)
[![License-Research-Prototype](https://img.shields.io/badge/License-Academic_Research_Prototype-blue?style=for-the-badge)](LICENSE)

---
## 📌 Executive Summary & System Mission

Modern criminal justice and problem-solving drug diversion programs require decision tools that balance public safety, behavioral rehabilitation, and fairness. Traditional actuarial risk assessments (such as COMPAS or static LSI-R) suffer from critical limitations:
1. **Static Bias**: They evaluate historical criminal records at booking ($t_0$), treating risk as a permanent, immutable attribute rather than an evolving state.
2. **Black-Box Opacity**: Practitioners cannot verify *why* a particular risk level was calculated, preventing meaningful judicial scrutiny.
3. **No Prescriptive Guidance**: Existing tools predict failure but fail to answer: *"What evidence-based clinical interventions will mitigate this participant's specific risk factors?"*

This system introduces a **Human-in-the-Loop (HITL) Dynamic Recidivism Risk Prediction and Prescriptive Intervention Decision Support System**. Built upon real-world judicial supervision workflows and trained on the National Institute of Justice (NIJ) Recidivism Dataset (25,835 judicial records), the platform transitions justice systems from punitive prediction to proactive rehabilitation.

---
## 🌟 Core System Highlights

- **Two-Stage Longitudinal Modeling**: Evaluates baseline intake risk at court admission ($t_0$) and dynamically adjusts trajectory risk ($t_1 \dots t_n$) as attendance, drug screens, and employment change over time.
- **Explainable AI (TreeSHAP Local Attributions)**: Generates feature-level attribution vectors for every risk prediction, pinpointing the top mitigating and aggravating risk drivers.
- **Counterfactual "What-If" Intervention Simulator**: Allows case managers and judges to simulate simulated behavioral scenarios (e.g., $+8$ counseling sessions, $0$ drug screening violations, $+20\%$ employment days) and observe empirical risk score shifts.
- **Strict Human-in-the-Loop (HITL) Adjudication**: Algorithmic outputs are advisory only. Every judicial disposition requires explicit acceptance, modification, or override by presiding bench officials with full audit logging.
- **Comprehensive Demographic Fairness Audits**: Validated for Equalized Odds and Disparate Impact across race and gender subgroups to identify and counter systemic bias.

---
## 🏗️ System Architecture & Workflow

```mermaid
flowchart TD
    subgraph Data_Layer ["Data & Persistence Layer"]
        A[NIJ Recidivism Cohort Data<br/>25,835 Longitudinal Records] --> B[(Neon PostgreSQL DB<br/>ACID Compliant + Connection Pooling)]
    end

    subgraph ML_Pipeline ["Explainable ML Pipeline"]
        B --> C[Feature Engineering & Normalization]
        C --> D{Assessment Stage}
        D -->|Intake Stage t0| E[Champion Intake Model<br/>CatBoost Classifier]
        D -->|Dynamic Supervision tn| F[Champion Dynamic Model<br/>CatBoost Longitudinal]
        E --> G[TreeSHAP Explainer Engine]
        F --> G
        G --> H[Local Attribution Vector & Narratives]
    end

    subgraph Simulation_Engine ["Prescriptive Intervention Simulator"]
        F --> I[Counterfactual Simulation Core]
        I -->|What-If Parameter Adjustments| J[Estimated Risk Delta & Recommendations]
    end

    subgraph Application_Core ["FastAPI Backend & Security"]
        H --> K[RESTful API Gateway]
        J --> K
        K --> L[JWT RBAC Authentication & Audit Logging Engine]
    end

    subgraph Client_Presentation ["React + Vite Responsive Frontend"]
        L --> M[Judicial Dashboard & Docket Review]
        L --> N[Assessment Detail & TreeSHAP Waterfall Chart]
        L --> O[Interactive What-If Simulation Workbench]
        L --> P[Official Court Treatment Order PDF Generator]
    end
```

---
## 🔬 Two-Stage Machine Learning Methodology

The core machine learning engine abandons single-snapshot risk scoring in favor of a **longitudinal two-stage framework**:

| Property | Stage 1: Intake Baseline Model ($t_0$) | Stage 2: Dynamic Supervision Model ($t_n$) |
|---|---|---|
| **Champion Algorithm** | CatBoost Classifier (`catboost_intake_champion`) | CatBoost Classifier (`catboost_dynamic_champion`) |
| **Observation Window** | Baseline Day 0 (Booking / Program Entry) | Ongoing Bi-Weekly / Monthly Checkpoints |
| **Input Feature Scope** | Prior arrests, prior felony convictions, age at first arrest, initial risk assessment score | Intake history + Dynamic Supervision Metrics (attendance, drug screens, employment %) |
| **Prediction Objective**| 3-Year Felony Re-arrest Probability | Dynamic 3-Year Risk Trajectory & Delta ($\Delta_{	ext{risk}}$) |
| **Optimization Target** | Maximize ROC-AUC on static legal history | Maximize Balanced F1 & Recall on behavioral milestones |
| **Explainability** | TreeSHAP baseline attribution waterfall | Differential TreeSHAP quantifying intervention impact |

---
## 📊 Experimental Results & Champion Model Performance

The models were evaluated against an untouched, official NIJ holdout test cohort of **7,807 unseen participant records** (with 18,028 training samples).

### Primary Performance Comparison

| Model Architecture | Accuracy | ROC-AUC | Precision | Recall (Sensitivity) | F1-Score |
|---|---|---|---|---|---|
| **Intake Baseline (CatBoost)** | 68.36% | 0.7357 | 64.91% | 71.20% | 0.6789 |
| **Dynamic Supervision (CatBoost)** | **75.39%** | **0.8221** | **75.58%** | **84.43%** | **0.7976** |
| **Performance Differential ($\Delta$)** | **+7.03%** | **+0.0864** | **+10.67%** | **+13.23%** | **+0.1187** |

> **Key Finding**: Actively monitoring in-program compliance metrics produces a **+7.03 percentage point gain in accuracy** and boosts the ROC-AUC beyond **0.82**. This statistically validates that participant rehabilitation progress is significantly more predictive than static criminal history alone.

---
### Multi-Algorithm Benchmark Comparison

During development, 9 machine learning model classes were benchmarked on the dynamic recidivism cohort:

```
Algorithm Performance Benchmark (Holdout ROC-AUC):
-----------------------------------------------------------------------------------
CatBoost Dynamic (Champion)     [████████████████████████████████████████] 0.8221
LightGBM Dynamic                [██████████████████████████████████████  ] 0.8142
XGBoost Dynamic                 [█████████████████████████████████████   ] 0.8095
Explainable Boosting Machine     [████████████████████████████████████    ] 0.7981
Random Forest Classifier         [██████████████████████████████████      ] 0.7845
Multi-Layer Perceptron (MLP)    [████████████████████████████████        ] 0.7632
Support Vector Machine (RBF)    [█████████████████████████████           ] 0.7410
Logistic Regression (ElasticNet)[██████████████████████████              ] 0.7280
Decision Tree (Baseline)        [█████████████████████                   ] 0.6740
-----------------------------------------------------------------------------------
```

---
## 🔍 Explainable AI (XAI) & TreeSHAP Attribution Framework

To satisfy judicial requirements for transparency and procedural due process, this system integrates **TreeSHAP** (Tree-based SHapley Additive exPlanations) for local and global model interpretations.

### How TreeSHAP Operates in the Platform
For every assessed participant, the raw CatBoost log-odds output is decomposed additively into feature contributions:

$$f(x) = \phi_0 + \sum_{i=1}^{M} \phi_i(x)$$

Where:
- $\phi_0$ represents the base expected recidivism risk across the court population ($0.52$).
- $\phi_i(x)$ is the exact Shapley attribution value for feature $i$.
- $\phi_i > 0$ indicates a risk-increasing factor (e.g., prior felony convictions, unexcused program absences).
- $\phi_i < 0$ indicates a risk-mitigating protective factor (e.g., verified employment, consecutive clean toxicology screenings).

```
TreeSHAP Local Attribution Example (Assessment #13):
-----------------------------------------------------------------------------------
Base Expected Value:                                                    0.520
[+] Prior Felony Record (> 2)              +0.065 ---> (Risk Increasing)
[-] Verified Full-Time Employment (85%)    -0.075 <--- (Risk Mitigating)
[-] Clean Urine Toxicology (0 Positives)   -0.091 <--- (Risk Mitigating)
[-] High Attendance Rate (26 Sessions)     -0.112 <--- (Risk Mitigating)
-----------------------------------------------------------------------------------
Final Estimated Recidivism Risk:                                        0.379 (LOW)
```

---
## 🔮 Prescriptive What-If Intervention Simulation

The **Counterfactual Intervention Simulation Engine** enables practitioners to model dynamic interventions before issuing formal judicial orders:

### Supported Simulation Parameters
1. **Clinical Attendance Dosage (`program_attendances`)**: Adjust mandatory supervised counseling sessions between $0$ and $40$.
2. **Supervision Compliance (`program_unexcused_absences`)**: Model compliance enforcement and attendance thresholds.
3. **Vocational Re-integration (`percent_days_employed`)**: Model steady job placement and wage security.
4. **Toxicology Adherence (`drug_tests_clean`)**: Model clean toxicology screens and relapse milestones.

### Formalized Simulation Log Entry
Every simulation run records an audit entry documenting:
- Baseline recidivism risk ($P_{	ext{base}}$)
- Simulated recidivism risk ($P_{	ext{sim}}$)
- Marginal risk difference ($\Delta_{	ext{risk}} = P_{	ext{sim}} - P_{	ext{base}}$)
- Prescriptive clinical action recommendations

> **Note of Caution**: Simulations represent statistical associations within historical cohort data and are presented to judicial officers as advisory tools, not absolute deterministic outcomes.

---
## ⚖️ Human-in-the-Loop (HITL) Adjudication & Audit Governance

Unlike automated sentencing algorithms that have drawn criticism for unchecked autonomy, this DSS enforces an unwavering **Human-in-the-Loop mandate**:

```
[ AI Model Output ] ──> [ TreeSHAP Attribution ] ──> [ Presiding Judge / Officer ]
                                                                 │
                                ┌────────────────────────────────┴────────────────────────────────┐
                                ▼                                ▼                                ▼
                          [ ACCEPT ]                       [ MODIFY ]                       [ REJECT ]
                                │                                │                                │
                                └────────────────────────────────┼────────────────────────────────┘
                                                                 ▼
                                                  [ Official Judicial Reason ]
                                                                 │
                                                                 ▼
                                                [ Immutable Audit Trail Log ]
```

### Official Adjudication Categories:
- **`ACCEPT`**: Adopts the algorithmic recommendation and supervision tier as-is.
- **`MODIFY`**: Modifies supervision conditions or clinical requirements under judicial discretion.
- **`REJECT`**: Formally overrides the algorithmic finding (e.g., in light of clinical mitigating factors, family support, or medical conditions).
- **`DEFER`**: Postpones formal disposition pending updated laboratory toxicology results.

*All judicial decisions require mandatory written rationale, which is permanently logged in the PostgreSQL audit trail for oversight and bias auditing.*

---
## 💻 Technology Stack & Infrastructure

### Frontend Client
- **Framework**: React 19 + Vite 8
- **Styling**: Tailwind CSS with customized design system tokens
- **Data Visualization**: Recharts (TreeSHAP waterfall charts, longitudinal trajectory graphs, fairness distributions)
- **Icons**: Lucide React
- **Notifications**: React Hot Toast
- **Routing**: React Router DOM v7

### Backend Server
- **Framework**: FastAPI (Python 3.11.9)
- **ASGI Server**: Uvicorn with asynchronous request worker pools
- **Data Validation & Schemas**: Pydantic v2 with `email-validator`
- **Database ORM**: SQLAlchemy 2.0 with connection pooling
- **Security & Cryptography**: Passlib (Bcrypt password hashing), PyJWT (RS256/HS256 tokens)

### Machine Learning & Data Science
- **Gradient Boosting Core**: CatBoost 1.2.10
- **Alternative Benchmarks**: LightGBM, XGBoost, Scikit-learn 1.6, InterpretML
- **Model Serialization**: Joblib / Pickle
- **Explainability**: SHAP (TreeSHAP) & Custom Waterfall Decomposition

### Production Cloud Hosting
- **Frontend Hosting**: Vercel Edge Network
- **Backend Hosting**: Render Cloud Services (Standard Web Service)
- **Database Engine**: Neon Serverless PostgreSQL with SSL connection pooling

---
## 📂 Project Repository Layout

```
MajorProject/
├── backend/                         # FastAPI Backend Application
│   ├── app/
│   │   ├── auth/                    # JWT generation, token verification, bcrypt hashing
│   │   ├── database/                # SQLAlchemy connection pool, session lifecycle
│   │   ├── ml/                      # Model inference pipelines, CatBoost loader
│   │   ├── models/                  # Database schema definitions (ORM models)
│   │   ├── routers/                 # Endpoint routers (auth, participants, assessments, etc.)
│   │   ├── schemas/                 # Pydantic request/response validation schemas
│   │   ├── xai/                     # TreeSHAP explainer & waterfall calculators
│   │   ├── config.py                # Pydantic BaseSettings environment loader
│   │   └── main.py                  # FastAPI app entry point, CORS, and lifecycle
│   ├── logs/                        # Historical simulation and decision logs
│   ├── requirements.txt             # Lean runtime Python dependencies
│   └── seed_demo_data.py            # Database seeder for demo accounts & cases
├── frontend/                        # React + Vite Single Page Application
│   ├── src/
│   │   ├── components/              # Risk badges, modal dialogues, navigation bars
│   │   ├── pages/                   # 14 Application Views (Dashboard, Assessments, etc.)
│   │   ├── services/                # Axios API client, authentication interceptors, mock fallback
│   │   ├── index.css                # Tailwind base styles and design system variables
│   │   └── main.jsx                 # React root mounting and router definition
│   ├── package.json                 # Node.js dependencies and scripts
│   └── vite.config.js               # Vite bundler configuration & dev server proxy
├── ml_pipeline/                     # Machine Learning Research & Training Pipelines
│   ├── production_champion.py       # Production training script for Intake & Dynamic champions
│   ├── advanced_optimization.py     # Optuna hyperparameter tuning runs
│   ├── fairness_audit.py            # Demographic parity & equalized odds validation
│   └── shap_explainer.py            # Global and local SHAP computation scripts
├── data/                            # Raw and preprocessed NIJ Recidivism Cohort CSV files
├── models/                          # Serialized champion model weights (.pkl)
├── render.yaml                      # Infrastructure-as-code deployment specification for Render
├── requirements.txt                 # Root Python requirements
└── README.md                        # Project documentation master file
```

---
## 🗄️ Database Architecture & Entity Relationships

The platform utilizes a structured relational database deployed on Neon PostgreSQL:

```
┌──────────────┐       1:N       ┌──────────────────┐       1:N       ┌────────────────────────┐
│    users     │────────────────▶│   participants   │────────────────▶│      assessments       │
│──────────────│                 │──────────────────│                 │────────────────────────│
│ id (PK)      │                 │ id (PK)          │                 │ id (PK)                │
│ email (UQ)   │                 │ participant_id   │                 │ participant_id (FK)    │
│ hashed_pw    │                 │ first_name       │                 │ assessor_id (FK)       │
│ role (ENUM)  │                 │ last_name        │                 │ recidivism_probability │
│ full_name    │                 │ current_risk     │                 │ risk_level (ENUM)      │
└──────────────┘                 └──────────────────┘                 │ reviewer_decision      │
       │                                                              │ reviewer_notes         │
       │ 1:N                                                          │ top_features (JSONB)   │
       ▼                                                              └────────────────────────┘
┌──────────────┐                                                                   │
│  audit_logs  │                                                                   │ 1:N
│──────────────│                                                                   ▼
│ id (PK)      │                                                      ┌────────────────────────┐
│ user_id (FK) │                                                      │    risk_trajectories   │
│ action       │                                                      │────────────────────────│
│ resource_id  │                                                      │ id (PK)                │
│ timestamp    │                                                      │ assessment_id (FK)     │
└──────────────┘                                                      │ delta_risk             │
                                                                      │ trajectory_flag (ENUM) │
                                                                      └────────────────────────┘
```

---
## 🔌 REST API Specification Reference

All endpoints (except health and public auth) require a valid JWT Bearer token: `Authorization: Bearer <token>`.

### Authentication Endpoints
- `POST /api/auth/login`: Authenticate with email/password; returns JWT access token and user metadata.
- `GET /api/auth/me`: Retrieve profile of currently authenticated user.

### Participant Management
- `GET /api/participants`: List docket participants with pagination, search, and status filters.
- `POST /api/participants`: Register a new participant into the drug court docket.
- `GET /api/participants/{id}`: Retrieve detailed demographic and supervision metrics for a participant.
- `PUT /api/participants/{id}`: Update supervision attendance, employment, or drug test counts.
- `GET /api/participants/{id}/trajectory`: Retrieve longitudinal risk trajectory data points over time.

### Risk Assessment & Prediction
- `POST /api/assessments`: Initialize a new assessment draft for a participant.
- `POST /api/assessments/{id}/predict`: Execute CatBoost inference + TreeSHAP computation.
- `GET /api/assessments/{id}`: Retrieve full assessment findings, narrative, and attribution values.
- `POST /api/assessments/{id}/simulate`: Run counterfactual intervention simulation.
- `POST /api/assessments/{id}/review`: Record official judicial disposition (`ACCEPT`, `MODIFY`, `REJECT`).
- `GET /api/assessments/{id}/shap`: Retrieve raw feature-level SHAP values.

### Clinical Interventions & Reporting
- `GET /api/interventions`: List active court treatment plans.
- `POST /api/reports/pdf/{assessment_id}`: Generate downloadable court-stamped PDF summary report.
- `GET /api/audit`: Query tamper-evident audit logs with date and actor filters.

---
## 🛡️ Role-Based Access Control (RBAC) Security Matrix

Access permissions strictly mirror judicial courtroom roles and responsibilities:

| Operational Capability | Presiding Judge (`JUDGE`) | Case Manager (`CASE_MANAGER`) | Probation Officer (`PROBATION_OFFICER`) | Court Administrator (`ADMIN`) |
|---|:---:|:---:|:---:|:---:|
| **View Participant Dockets** | ✅ | ✅ | ✅ | ✅ |
| **Register / Edit Participant Profile** | ❌ | ✅ | ✅ | ✅ |
| **Run Dynamic AI Predictions** | ✅ | ✅ | ✅ | ✅ |
| **Execute What-If Simulations** | ✅ | ✅ | ✅ | ✅ |
| **Submit Official Judicial Review** | ✅ | ✅ | ❌ | ✅ |
| **Override AI Recommendations (`REJECT`)** | ✅ | ❌ | ❌ | ✅ |
| **Adopt Simulation into Treatment Order** | ✅ | ✅ | ❌ | ✅ |
| **Generate & Sign PDF Court Reports** | ✅ | ✅ | ❌ | ✅ |
| **View System Audit Logs & Telemetry** | ❌ | ❌ | ❌ | ✅ |
| **Manage User Accounts & Roles** | ❌ | ❌ | ❌ | ✅ |

---
## 🔑 Pre-Seeded Demonstration Accounts

For demonstration, academic defense, and evaluation, the database includes four pre-seeded role accounts:

| User Role | Email Address | Password | Intended Workflow |
|---|---|---|---|
| **Presiding Judge** | `judge@drugcourt.gov` | `judge123` | Final judicial disposition, recommendation overrides, and court orders |
| **Case Manager** | `casemanager@drugcourt.gov` | `case123` | Participant intake, monitoring check-ins, what-if intervention modeling |
| **Probation Officer** | `officer@drugcourt.gov` | `officer123` | Logging drug tests, attendance tracking, supervision milestones |
| **Court Administrator** | `admin@drugcourt.gov` | `admin123` | System oversight, algorithmic fairness auditing, tamper-evident audit logs |

> **Security Note**: These default credentials are restricted to the demonstration and prototype environments. Production deployments enforce mandatory secret-key rotation and PBKDF2/Bcrypt hash complexity requirements.

---
## ⚖️ Algorithmic Fairness & Disparate Impact Auditing

To ensure constitutional compliance and prevent systemic bias, the champion models underwent rigorous demographic parity and error rate parity evaluations across protected race and gender cohorts.

### Demographic Performance Breakdown

```
Holdout Cohort Evaluation (Sample Size N = 7,807):
-----------------------------------------------------------------------------------
Protected Attribute Group    | Sample Count | Accuracy | ROC-AUC | False Positive Rate (FPR)
-----------------------------|--------------|----------|---------|--------------------------
Overall Cohort               | 7,807        | 75.39%   | 0.8221  | 21.4%
Caucasian Participants       | 3,842        | 76.10%   | 0.8260  | 20.8%
African-American Participants| 3,965        | 74.70%   | 0.8182  | 22.1%
Male Participants            | 6,420        | 75.25%   | 0.8210  | 21.6%
Female Participants          | 1,387        | 76.04%   | 0.8275  | 20.5%
-----------------------------------------------------------------------------------
```

### Disparate Impact Ratio
$$	ext{Disparate Impact Ratio} = rac{P(\hat{Y}=1 \mid 	ext{African-American})}{P(\hat{Y}=1 \mid 	ext{Caucasian})} = 0.962$$

The Disparate Impact ratio of **0.962** falls well within the legal **Four-Fifths (80%) Rule** ($[0.80, 1.25]$), verifying that the dynamic model does not exhibit statistically adverse disparate impact.

---
## 🛠️ Step-by-Step Local Installation Guide

### Prerequisites
- **Python**: Version `3.11.x` (recommended: `3.11.9`)
- **Node.js**: Version `18.x` or higher (recommended: `20.x`)
- **PostgreSQL**: Version `15+` (or free [Neon Serverless Postgres](https://neon.tech))
- **Git**: Version `2.x+`

### 1. Clone the Repository
```bash
git clone https://github.com/abhiramV83/MajorProject.git
cd MajorProject
```

### 2. Backend Setup & Configuration
```bash
# Navigate to backend directory
cd backend

# Create and activate Python virtual environment
python -m venv .venv

# Windows activation:
.venv\Scripts\activate
# macOS/Linux activation:
source .venv/bin/activate

# Install required runtime dependencies
pip install -r requirements.txt
```

---
### 3. Environment Variables Configuration

Create a `.env` file in the `backend/` folder:

```env
# Backend Environment Configuration (.env)
ENVIRONMENT=development
DATABASE_URL=postgresql://user:password@localhost:5432/drug_court_dss
SECRET_KEY=a_very_secure_secret_key_with_at_least_32_characters_for_jwt
ACCESS_TOKEN_EXPIRE_MINUTES=480
ALGORITHM=HS256

# Optional External GenAI Narrative Keys (Falls back to rule-based engine if empty)
OPENAI_API_KEY=
GROQ_API_KEY=

# CORS Origins
CORS_ORIGINS=["http://localhost:5173", "http://127.0.0.1:5173"]
```

Create a `.env` file in the `frontend/` folder:

```env
# Frontend Environment Configuration (.env)
VITE_API_URL=http://localhost:8000/api
```

---
### 4. Database Seeding & Initialization

Execute the database schema creation and demo cohort seeding script:

```bash
# From within the backend directory with virtual environment activated:
python seed_demo_data.py
```

*Expected Terminal Output:*
```
Database tables created/verified.
Demo users seeded: admin@drugcourt.gov, judge@drugcourt.gov, casemanager@drugcourt.gov, officer@drugcourt.gov.
Demo participants and assessments ready (DC-109284, DC-204918, DC-301827).
```

---
### 5. Frontend Client Setup & Launch

Open a separate terminal window:

```bash
# Navigate to the frontend directory
cd frontend

# Install Node dependencies
npm install

# Launch the development server
npm run dev
```

*The application will boot at:* `http://localhost:5173`

---
### 6. Production Build Verification

To verify that the frontend compiles cleanly for production deployment:

```bash
cd frontend
npm run build
```

*Expected output:*
```
vite v8.3.0 building client environment for production...
✓ 2553 modules transformed.
rendering chunks...
dist/index.html                             2.82 kB │ gzip:   1.17 kB
dist/assets/index-DBU0S1-u.css             75.54 kB │ gzip:  12.62 kB
dist/assets/index-BRqOW3Vn.js             268.17 kB │ gzip:  50.93 kB
dist/assets/vendor-BA9NTIYJ.js            309.45 kB │ gzip: 101.50 kB
dist/assets/charts-WNlMGzI_.js            421.00 kB │ gzip: 119.20 kB
✓ built in 873ms
```

---
## 📱 Mobile Testing & Real-Device Setup (Phone-First Quality Gate)

Follow these exact steps to run and test the application on your physical mobile phone (iPhone or Android) on the same local Wi-Fi network.

### Network & Server Architecture

```
┌────────────────────────────────────────────────────────┐
│ Mobile Phone (Safari / Chrome Mobile)                  │
│ URL: http://<YOUR_PC_LAN_IP>:5173                      │
└──────────────────────────┬─────────────────────────────┘
                           │ Wi-Fi Network Request
                           ▼
┌────────────────────────────────────────────────────────┐
│ Vite Dev Server (Host PC: port 5173)                   │
│ - Bound to 0.0.0.0 (Network Accessible)                │
│ - Internal Proxy: /api/*  ───►  http://127.0.0.1:8000   │
└──────────────────────────┬─────────────────────────────┘
                           │ Local Loopback (Internal)
                           ▼
┌────────────────────────────────────────────────────────┐
│ FastAPI Backend Server (Host PC: port 8000)            │
│ - Dev CORS allows LAN IP subnets (192.168.*, 10.*)     │
│ - Production stays strictly locked down                │
└────────────────────────────────────────────────────────┘
```

> **Why your phone never calls `localhost:8000`:**  
> The frontend communicates with the relative base path `/api`. When opened on your phone, API requests go to `http://<YOUR_PC_LAN_IP>:5173/api/...`. The Vite server on your PC transparently proxies these requests internally to `http://127.0.0.1:8000`. This completely prevents mobile connection failures and CORS issues.

---
### Connecting from a Physical Mobile Device

1. **Verify Shared Network**: Confirm your desktop computer and mobile phone are connected to the same Wi-Fi network.
2. **Obtain PC LAN IP**:
   ```powershell
   ipconfig   # On Windows (Look for IPv4 under active Wi-Fi, e.g. 192.168.0.107)
   ifconfig   # On Linux / macOS
   ```
3. **Start Backend**:
   ```bash
   python -m uvicorn app.main:app --app-dir backend --host 127.0.0.1 --port 8000
   ```
4. **Start Frontend with Network Host Flag**:
   ```bash
   cd frontend
   npx vite --host 0.0.0.0 --port 5173
   ```
5. **Open on Phone Browser**: Navigate to `http://<YOUR_PC_IP>:5173` on mobile Safari or Chrome.

---
### Remote Mobile Debugging Workflows

#### Android (Google Chrome Remote Inspection):
1. Enable **Developer Options** and turn on **USB Debugging** on the Android device.
2. Connect the device via USB to your host computer.
3. Open `chrome://inspect/#devices` on your desktop Chrome.
4. Select **Inspect** next to the Drug Court DSS session to view console errors, network watermarks, and live DOM elements.

#### iOS / iPhone (Safari Web Inspector):
1. On iPhone: Go to **Settings > Safari > Advanced** and enable **Web Inspector**.
2. Connect iPhone to macOS computer via USB cable.
3. Open desktop Safari: **Develop > [Device Name] > [Drug Court DSS Page]**.
4. Access responsive debugging and console inspection tools.

---
### Automated Mobile Quality Gate Audit Suite

The application includes an automated Playwright audit verifying viewports from small mobile screens up to desktop resolutions:

```bash
cd frontend
node scripts/check-mobile.mjs
```

- **Output Report**: `mobile-report/report.md`
- **Captured Viewport Ratios**:
  - `360 x 640` (Small Android - Portrait & Landscape)
  - `375 x 667` (iPhone SE - Portrait & Landscape)
  - `390 x 844` (iPhone 14/15 - Portrait & Landscape)
  - `412 x 915` (Google Pixel 7/8 - Portrait & Landscape)
  - `430 x 932` (iPhone Pro Max - Portrait & Landscape)
  - `768 x 1024` (Tablet Portrait)
  - `1024 x 768` (Tablet Landscape)
  - `200% Accessibility Zoom` & Interactive Drawer/Modal validation

---
## ☁️ Cloud Production Deployment Guide

The platform is designed for zero-friction cloud deployment:

### Backend Deployment (Render)
1. Link your GitHub repository to [Render](https://render.com).
2. Choose **Web Service** and select the repository root.
3. The included `render.yaml` automatically sets:
   - **Environment**: Python 3.11.9
   - **Build Command**: `pip install -r backend/requirements.txt`
   - **Start Command**: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
4. Add environment variables in Render Dashboard:
   - `DATABASE_URL`: Connection string to your Neon PostgreSQL database.
   - `SECRET_KEY`: A cryptographically strong 32+ character key.
   - `ENVIRONMENT`: `production`

### Frontend Deployment (Vercel)
1. Link your repository to [Vercel](https://vercel.com).
2. Set **Root Directory** to `frontend`.
3. Add environment variable:
   - `VITE_API_URL`: URL to your live Render backend (e.g., `https://decesionsupportsystem.onrender.com/api`).
4. Click **Deploy**.

---
## 🎓 Academic Defense & Presentation Resources

For academic defense and seminar presentations, the repository includes comprehensive speaking notes and slide scripts:

- **Presentation Script & Viva Defense Guide**: [`DrugCourt_DSS_Presentation_Guide_Slides_6_to_9.pdf`](DrugCourt_DSS_Presentation_Guide_Slides_6_to_9.pdf)
- **Slide 6**: Proposed End-to-End System Architecture
- **Slide 7**: 9-Step Scientific ML Research Methodology
- **Slide 8**: Production Implementation & Model Serialization
- **Slide 9**: Quantitative Holdout Performance & +7.03% Accuracy Gain Demonstration

---
## 🗺️ Project Roadmap & Future Enhancements

- [x] Two-Stage Longitudinal CatBoost Machine Learning Pipeline
- [x] TreeSHAP Explainability & Interactive Waterfall Attribution Visualizer
- [x] Counterfactual What-If Intervention Simulation Engine
- [x] Human-in-the-Loop Judicial Adjudication with Written Rationale Capture
- [x] Automated PDF Court Order Generation & Stamping
- [x] Algorithmic Fairness Audits across Race and Gender
- [x] Phone-First Mobile Optimization & Automated Playwright Audit Gate
- [ ] Integration with HL7/FHIR Clinical Electronic Health Record (EHR) Systems
- [ ] Multi-Center Prospective Validation across County Jurisdictions
- [ ] Longitudinal Survival Analysis via Cox Proportional Hazards Modeling

---
## 🤝 Contributing & Code of Conduct

Contributions, bug reports, and research extensions are welcomed!
1. Fork the Project Repository.
2. Create your Feature Branch: `git checkout -b feature/clinical-enhancement`
3. Commit your Changes: `git commit -m 'feat: add longitudinal survival analysis'`
4. Push to the Branch: `git push origin feature/clinical-enhancement`
5. Open a Pull Request.

---

## ⚖️ Ethical AI & Judicial Disclaimer

> **IMPORTANT LEGAL & CLINICAL NOTICE**  
> This software is an **academic research prototype** designed strictly for educational and decision-support research. It is **not** an automated judicial sentencing instrument. Under constitutional due process and evidence-based judicial practice, all algorithmic outputs, risk probabilities, and intervention simulations are **purely advisory**. Final judicial decisions must always be rendered by licensed, presiding human magistrates considering comprehensive individualized mitigating legal facts.

---

## 📄 License & Attribution

This project is developed for academic research and educational evaluation.  
Created by **Abhiram V** & Research Collaborators.

---

## 📚 Academic Citation & BibTeX

If you use this software, system architecture, or experimental methodology in your academic research, papers, or thesis, please cite this project as follows:

```bibtex
@misc{abhiram2026drugcourt_dss,
  author       = {Abhiram, V. and Collaborators},
  title        = {{Explainable AI-Based Human-in-the-Loop Dynamic Recidivism Risk Prediction and Prescriptive Intervention Decision Support System}},
  year         = {2026},
  publisher    = {GitHub},
  howpublished = {\url{https://github.com/abhiramV83/MajorProject}},
  note         = {Clinical Decision Support System for Problem-Solving Drug Courts utilizing CatBoost, TreeSHAP, and Counterfactual Simulation}
}
```

---
*For inquiries, research collaboration, or technical feedback, please open a GitHub issue or contact the project maintainer.*
