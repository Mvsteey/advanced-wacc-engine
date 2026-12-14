# Advanced WACC & Cost of Capital Engine

Full-stack corporate finance analytics for capital structure, required returns, and global sovereign risk, with BRICS as a priority.

## Features

| Workspace | Capabilities |
|---|---|
| Executive Dashboard | WACC, equity and debt contributions, capital structure |
| Calculator | CAPM, empirical and industry beta, SEC debt costs, historical research imports |
| Scenarios | Sensitivity analysis, custom scenarios and global country comparisons |
| Reports | Excel, PDF, HTML and DCF-compatible assumptions exports |

## Technology

React · TypeScript · Tailwind CSS · Recharts · FastAPI · Python · pandas · SciPy · openpyxl · ReportLab

## Application previews

### Executive Dashboard

![Executive Dashboard](docs/screenshots/dashboard.webp)

### WACC Calculator

![WACC Calculator](docs/screenshots/calculator.webp)

### Historical Equity Risk Premium

![Historical ERP](docs/screenshots/historical-erp.webp)

### Long-term ERP series

![Long-term ERP](docs/screenshots/historical-erp-long-term.webp)

Screenshots show an owner-operated local instance. Historical values are subject to the research limitations below.

## Run locally

```bash
git clone https://github.com/Mvsteey/advanced-wacc-engine.git
cd advanced-wacc-engine
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt -r requirements-capital-api.txt
python -m uvicorn capital_api:app --host 127.0.0.1 --port 8000
```

In another terminal:

```bash
cd advanced-wacc-engine/frontend
npm install
npm run dev
```

Open the Vite URL. API documentation: http://127.0.0.1:8000/docs.

## Reference calculation

Risk-free rate 4%, beta 1.4, ERP 5%, pre-tax debt cost 5%, tax 20%, debt weight 20%, zero country premium: cost of equity 11%, after-tax debt cost 4%, WACC 9.60%. These are illustrative assumptions.

## Research integrity

Historical research CSVs are imported locally, not bundled. Legacy benchmarks are provisional and unverified. Missing observations are not imputed. Historical accounting debt costs are not marginal borrowing rates. SEC retrieval requires a compliant contact and network access. Structural data validation does not establish source accuracy or redistribution rights.

## Validation

[GitHub Actions](https://github.com/Mvsteey/advanced-wacc-engine/actions) runs Python regression tests, notebook execution, frontend compilation and browser acceptance. Independent financial and browser validation passed on commit `c4e7291`. Subsequent documentation changes require revalidation.

## Documentation

[Methodology](docs/methodology.md) · [Data guide](docs/market-data.md) · [Financial audit](docs/financial-methodology-audit.md) · [Changelog](CHANGELOG.md)

MIT license. Educational research software, not financial advice.

## Known limitations

- A user-provided local screenshot showed a Not Found error in historical sovereign risk intelligence; the cause has not been established.
- Configurable scenario outputs and displayed differences require further reconciliation against the selected base case. Do not rely on these outputs for financing decisions until reconciled.
- Historical source values remain provisional unless independently verified.

These items are deferred to a future maintenance release.
