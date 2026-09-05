# AGENTS.md

## Project

A/B test analysis for a utility-bills (ЖКХ) payment form. The work lives in `notebook.ipynb`; `src/a_b_test_t_bank/` is unused scaffolding.

## Setup

```bash
uv sync          # creates .venv, installs deps (Python 3.14)
```

## Package manager

`uv` — lockfile is `uv.lock`, build backend is `uv_build`. Do not use pip/conda.

## Data

Excel file: `dannye-dlia-keisa-po-pa-cebbefc3-5b29-4f88-b6d4-3336c88d743f.xlsx`
- Sheet `Пользователи`: users (user_id, group, age, city, device_type) — 752 A / 751 B
- Sheet `Платежи`: payments (payment_id, user_id, group, step1–step4 timestamps) — many NaNs in later funnel steps

The Excel file has an open lock file (`.~lock...xlsx#`); do not rename or delete it.

## Analysis context

- Groups: A (control), B (treatment — simplified payment form)
- Funnel: step1_opened → step2_entered → step3_confirmed → step4_success
- Key metric: step1 → step4 conversion rate
- `user_id` in payments is float64 (1 NaN) — cast to int after merge

## Notebook conventions

- Kernel: `a-b-test-t-bank (3.14.7)`
- Libraries: pandas, numpy, matplotlib, seaborn (all in pyproject.toml)
- All analysis is in `notebook.ipynb` — there are no separate .py modules to run

## Git

3 commits total. No CI, no tests, no linting configured.
