# Implementation Plan

## 1. Current Status

This repository is currently a documentation scaffold. No dataset, source-code pipeline, trained model, API, or user interface is present yet.

This document defines a practical implementation sequence for the AI Demand Base project. The steps below are planned work, not claims that the features already exist.

## 2. Prerequisites

- Python 3.10 or later (select and pin the exact version when the environment is established).
- Git.
- A historical demand dataset with a date/time field and a numeric demand target.
- Optional supporting business variables, such as price, promotions, holidays, or stock availability, if they are available and relevant.

## 3. Recommended Implementation Phases

### Phase 1 — Define the forecasting problem

1. Identify what is being forecast (for example, units sold for a product).
2. Define the entity and time granularity (product-day, store-week, etc.).
3. Select the forecast horizon.
4. Document the target column, input columns, units, and business assumptions.
5. Record the dataset source and usage restrictions.

**Deliverable:** a documented dataset schema and forecasting objective.

### Phase 2 — Data ingestion and validation

1. Add source data to an approved local or remote location. Do not commit confidential data.
2. Implement a loader in `src/data/ingest.py`.
3. Validate required columns and data types in `src/data/validate.py`.
4. Check missing dates, null values, duplicates, negative or impossible demand values, and inconsistent categories.
5. Save validated output separately from raw input.

**Deliverable:** reproducible data-loading and validation steps with clear error messages.

### Phase 3 — Exploratory data analysis

1. Inspect date coverage and demand distributions.
2. Plot demand over time.
3. Examine trend, seasonality, and unusual spikes or drops.
4. Compare demand across relevant entities or categories.
5. Record data-quality limitations and observations.

**Deliverable:** a notebook in `notebooks/` with charts and written findings.

### Phase 4 — Feature engineering

Create features only when supported by the data and forecasting use case. Candidate features include:

- Calendar fields: day, week, month, quarter, and weekday.
- Lagged demand: previous period and other appropriate historical lags.
- Rolling statistics: moving averages or rolling standard deviations.
- Business signals: price, promotion, holiday, or availability indicators, when available.

For time-series validation, ensure each feature uses information that would have been available at the forecast time. Avoid using future values.

**Deliverable:** a reusable feature-building module in `src/features/build_features.py`.

### Phase 5 — Baseline model

1. Start with a simple benchmark, such as a last-period or seasonal-naive forecast when appropriate.
2. Split data chronologically into training and validation periods.
3. Train or calculate the baseline using training history only.
4. Store predictions and the configuration used to generate them.

**Deliverable:** a repeatable baseline forecast in `src/models/baseline.py`.

### Phase 6 — Model training and evaluation

1. Add candidate models only after the baseline is established.
2. Keep preprocessing and model fitting inside each training fold or training period.
3. Evaluate on held-out future periods; consider rolling-origin validation when enough history exists.
4. Report:
   - **MAE:** average absolute forecast error.
   - **RMSE:** square-root of mean squared error, giving larger errors more influence.
   - **MAPE:** percentage error where actual values are non-zero and sufficiently far from zero.
5. Compare candidate models with the baseline and document limitations.

**Deliverable:** training and evaluation modules under `src/models/` and `src/evaluation/`.

### Phase 7 — Forecast generation and reporting

1. Implement a prediction entry point in `src/forecasting/predict.py`.
2. Validate the requested forecast horizon and input features.
3. Generate forecasts with dates, entity identifiers, and predicted demand.
4. Export results to a documented format such as CSV.
5. Include model version, run date, training data range, and assumptions in the report metadata.

**Deliverable:** reproducible forecast output and an example report.

### Phase 8 — Tests and documentation

- Add unit tests for validation, feature generation, metric calculations, and prediction output.
- Test missing values, duplicate records, invalid dates, and zero actual values for percentage metrics.
- Document setup, dataset format, commands, expected outputs, and known limitations in the README.
- Keep dependencies pinned once the implementation environment is selected.

**Deliverable:** test suite and complete run instructions.

## 4. Suggested Development Commands

After the corresponding files have been created, a typical local setup may look like this:

```bash
git clone https://github.com/Praveen81234/AI-demand-base.git
cd AI-demand-base

python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# Install dependencies after requirements.txt is created
pip install -r requirements.txt
```

The exact training and prediction commands should be added after the project entry points are implemented. They are intentionally not specified yet.

## 5. Acceptance Criteria

The first working version should satisfy these checks:

- [ ] Forecast target, granularity, horizon, and dataset schema are documented.
- [ ] Data loading and validation run reproducibly.
- [ ] Raw data is not overwritten by preprocessing.
- [ ] Exploratory analysis describes trend and seasonality where present.
- [ ] A chronological baseline is implemented.
- [ ] Evaluation metrics are calculated correctly and documented.
- [ ] Forecast output includes dates and target/entity identifiers.
- [ ] Tests cover core data and metric behavior.
- [ ] Setup and execution instructions match the actual implementation.

## 6. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Incomplete or inconsistent data | Validate schema and report data-quality issues before training |
| Data leakage | Use chronological splits and training-only preprocessing |
| Sparse or zero demand | Choose metrics and baselines appropriate to the data |
| Overfitting | Compare with a simple baseline and use time-aware validation |
| Unavailable future business signals | Use only features known at forecast time or explicitly model their assumptions |
| Sensitive data exposure | Keep private data out of Git and document approved data handling |

## 7. Next Steps

Begin with the forecasting objective and dataset schema. Once a real dataset is available, implement ingestion and validation before selecting advanced models. Model choice, deployment, APIs, and dashboards should be decided only after the initial pipeline and evaluation results are understood.
