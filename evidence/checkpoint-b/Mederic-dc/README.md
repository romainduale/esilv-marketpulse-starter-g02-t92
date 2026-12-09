# Checkpoint B - Médéric

GitHub: @Mederic-dc

Status: COMPLETE

## Contributions

- Added a defensive check for empty price series in `index_by_date` (`src/analytics.py`) to prevent `IndexError` or `KeyError` edge cases.
- Created, pushed, and merged a feature pull request into `main` following team branching conventions.
- Reviewed and approved a teammate's pull request with constructive line-level feedback.

## Provider & Execution

- Yahoo Finance market data provider was used to fetch and display historical instrument series (`python src/main.py`).
- Instrument vs. benchmark comparison metrics (cumulative returns, volatility, Sharpe ratio, and relative spread) were computed and verified.

## Validation

- `python -m tests.test_analytics`
- `python -m unittest`
- `python src/main.py`

All analytics and provider tests passed without errors.

## Evidence

- `01_pull_request.png` — Merged pull request into `main` with peer approval
- `02_code_review.png` — Code review and approval submitted on teammate's pull request
- `03_yahoo_market_data.png` — Terminal execution output showing Yahoo Finance market data
- `04_instrument_benchmark.png` — Terminal execution output showing instrument vs. benchmark analytics
