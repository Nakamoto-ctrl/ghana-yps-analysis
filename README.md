# Ghana YPS — Youth, Peace & Security Policy Analysis

Data-driven policy analysis for Ghana's National Action Plan (NAP) on Youth, Peace & Security, aligned with **UN Security Council Resolution 2250 (2015)** and the **African Union YPS Framework**.

## Overview

This repository contains an end-to-end analytical pipeline built in a Jupyter Notebook covering:

| Module | Description |
|--------|-------------|
| **Data Acquisition** | Conflict events (ACLED/UCDP), socioeconomic indicators (World Bank/GSS GLSS7), and displacement data (UNHCR) |
| **Exploratory Data Analysis** | Temporal conflict trends, correlation matrices, Youth Vulnerability Index (YVI), and spatial heatmaps |
| **Predictive Modeling** | Ensemble ML (Random Forest + Gradient Boosting) with 12-month conflict probability forecasts |
| **Asomdwee Framework** | Culturally contextualized features: Nananom traditional-buffer index and institutional resilience scores |
| **Harmattan-Ballot Forecast** | Spatio-temporal 12-month risk forecast (April 2026 – March 2027) |
| **Policy Synthesis** | Auto-generated UNSCR 2250-aligned evidence brief and submission-ready dashboard figure |

## Repository Structure

```
Ghana/
├── Ghana_YPS_Analysis.ipynb   # Main analysis notebook
├── data/
│   ├── unhcr_ghana_displacement.csv
│   └── worldbank_ghana_indicators.csv
├── figures/                   # Generated output figures (fig1–fig6)
├── requirements.txt
└── .gitignore
```

## Getting Started

```bash
pip install -r requirements.txt
jupyter notebook Ghana_YPS_Analysis.ipynb
```

Run cells top-to-bottom. Data acquisition cells include automatic fallback sources, so no API keys are required to run the full pipeline.

## Key Findings

- Conflict events peak during **election years** (2016, 2020, 2024) — electoral-cycle amplification confirmed.
- **Northern, Savannah, and Upper East** regions score highest on the Youth Vulnerability Index.
- Random Forest model achieves **ROC-AUC ≈ 0.82**; top predictors are lag-1 conflict count and unemployment rate.
- **4–5 high-risk months** flagged in the April 2026–March 2027 forecast window (P > 0.65).

## Policy Alignment

- UN Security Council Resolution 2250 (2015) — five pillars
- African Union YPS Framework
- Ghana NAP 2026

## License

For academic and policy use. Data sources: ACLED, World Bank Open Data, UNHCR, Ghana Statistical Service (GSS GLSS7).
