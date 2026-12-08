# System Architecture

## 1. Project Overview

AI Demand Base is a planned AI-powered demand forecasting workspace. Its purpose is to use historical demand records and relevant business signals to estimate future demand and support planning decisions such as inventory, purchasing, staffing, and resource allocation.

**Current repository status:** documentation scaffold. The architecture below is a proposed design, not a description of already implemented services or deployed infrastructure.

## 2. High-Level Architecture

The system is organized as a data-to-forecast pipeline:

```mermaid
flowchart TD
    A[Historical demand data] --> C[Data ingestion]
    B[Supporting business signals] --> C
    C --> D[Data validation and cleaning]
    D --> E[Feature engineering]
    E --> F[Exploratory analysis]
    F --> G[Baseline forecasting model]
    G --> H[Model evaluation]
    H --> I{Performance acceptable?}
    I -- No --> J[Experiment and improve]
    J --> E
    I -- Yes --> K[Generate demand forecasts]
    K --> L[Forecast outputs and reports]
    L --> M[Planning decisions]
```

## 3. Main Components

| Component | Responsibility | Example output |
|---|---|---|
| Data sources | Provide historical demand and relevant business variables | CSV or database extracts |
| Ingestion | Load source data into the project workflow | Raw dataset |
| Validation and cleaning | Check schema, types, missing values, duplicates, and invalid records | Clean dataset and validation summary |
| Feature engineering | Create time-based and domain-relevant predictors | Feature table |
| Exploratory analysis | Inspect trend, seasonality, distributions, and unusual changes | Charts and analysis notes |
| Forecasting | Train a baseline model and produce future estimates | Forecast values |
| Evaluation | Compare forecasts with actual values using suitable metrics | MAE, RMSE, and applicable MAPE |
| Reporting | Present forecasts, assumptions, and limitations | CSV reports and documented results |

## 4. Data Flow

1. Collect historical demand observations and optional supporting variables.
2. Load the data while preserving a copy of the original input.
3. Validate required columns, data types, date ordering, duplicates, and missing values.
4. Clean or flag invalid records using documented rules.
5. Create time-based features such as day, week, month, and seasonal indicators where relevant.
6. Explore demand patterns and establish a simple baseline.
7. Train the forecasting model using a time-aware training/validation split.
8. Evaluate predictions against held-out actual values.
9. Generate forecasts and record the model configuration, evaluation results, and assumptions.

## 5. Proposed Repository Structure

The following structure is a target layout. Directories and modules should be added as implementation progresses.

```text
AI-demand-base/
├── data/
│   ├── raw/                 # Original input data (do not commit sensitive data)
│   ├── processed/            # Validated and transformed data
│   └── README.md            # Dataset sources and schema notes
├── notebooks/
│   └── exploratory-analysis.ipynb
├── src/
│   ├── data/
│   │   ├── ingest.py
│   │   └── validate.py
│   ├── features/
│   │   └── build_features.py
│   ├── models/
│   │   ├── baseline.py
│   │   └── train.py
│   ├── evaluation/
│   │   └── metrics.py
│   └── forecasting/
│       └── predict.py
├── reports/                 # Generated evaluation and forecast reports
├── tests/
├── models/                  # Optional model artifacts; avoid large files in Git
├── requirements.txt
├── ARCHITECTURE.md
├── IMPLEMENTATION.md
└── README.md
```

## 6. Quality, Reproducibility, and Safety

- Keep raw input data unchanged; write cleaned data to a separate location.
- Do not commit private, confidential, or personally identifiable business data.
- Use chronological splits for forecasting; do not randomly shuffle time-series observations.
- Fit preprocessing steps only on training data to reduce data leakage.
- Record dataset source, date range, target definition, features, model settings, and evaluation results.
- Compare advanced models against a simple baseline before claiming an improvement.
- Handle zero or near-zero actual values carefully when reporting MAPE.
- Keep generated datasets, model artifacts, and reports out of version control when they are large or sensitive.

## 7. Assumptions and Open Decisions

The repository currently contains only a documentation scaffold. The following decisions therefore remain open and must be confirmed during implementation:

- The exact demand target and forecast granularity (for example, product-day or store-week).
- Dataset source, schema, volume, and update frequency.
- Forecast horizon and retraining frequency.
- Baseline and candidate model selection.
- Whether a user interface, API, or scheduled batch workflow is required.
- Deployment environment and monitoring requirements.

These choices should be driven by the actual dataset and project requirements rather than assumed in advance.
