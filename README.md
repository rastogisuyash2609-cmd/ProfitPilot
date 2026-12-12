# ProfitPilot

ProfitPilot is a decision tool that recommends which customers to target and what price to offer so that profit rises, not just conversions or retention. It combines churn and uplift modelling with joint pricing, then writes a plain-language report in which every figure comes from the data.

## Problem
Retention and marketing teams usually optimise one thing at a time: who to target, or what to charge. ProfitPilot optimises both together and reports the expected profit impact.

## Features
- Churn prediction on the Telco customer dataset
- Uplift modelling on a 1M-row sample of the Criteo uplift dataset
- Joint pricing using the Telco price lever
- Deterministic grounded report: the same input always gives the same output, and each claim maps to a computed value
- Reproducible pipeline with tests

## Tech stack
Python 3.12, pandas, NumPy, scikit-learn, matplotlib, pytest

## Project structure
profitpilot/
  data/          loaders and sample data notes
  models/        churn, uplift and pricing models
  report/        grounded report generator
  tests/         unit tests
  requirements.txt
  README.md

## Setup
git clone https://github.com/<your-username>/profitpilot
cd profitpilot
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

## Usage
python -m profitpilot.run --config config.yaml
The report is written to outputs/report.md.

## Testing
pytest

## Data
- Telco Customer Churn (public)
- Criteo Uplift Modeling dataset (1M-row sample); download it separately and place it in data/

## License
MIT
