# Analytics Template

A Python analytics project template using UV for dependency management.

## Setup

1. Install [UV](https://docs.astral.sh/uv/)
2. Clone/copy this project
3. Run `uv sync` to install all dependencies into `.venv`
4. Open in VSCode and select the `.venv` Python interpreter

## Project Structure

```
analytics_template/
├── data/
│   ├── raw/          # Original data — never modified
│   ├── processed/    # Cleaned and transformed data
│   └── exports/      # Final outputs (CSV, Excel, etc.)
├── notebooks/        # Jupyter notebooks for exploration
├── src/              # Reusable Python scripts and modules
├── reports/          # Charts, PDFs, presentation outputs
├── .env              # Secrets (gitignored — never commit)
├── pyproject.toml    # Project config and dependencies
└── README.md
```

## Key Packages

- **pandas, numpy, scipy** — data wrangling and math
- **matplotlib, seaborn, plotly** — visualization
- **jupyter, ipykernel** — notebooks
- **scikit-learn** — machine learning
- **openpyxl, xlrd** — Excel support
- **python-dotenv** — load secrets from `.env`

## Running Jupyter

```bash
uv run jupyter lab
```
