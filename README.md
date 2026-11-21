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
