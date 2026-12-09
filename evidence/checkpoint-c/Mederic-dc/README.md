# Checkpoint C - Médéric

GitHub: @Mederic-dc

Status: COMPLETE

## Contributions

I added a defensive guard for empty price lists in the analytics module (`index_by_date`), added a footer displaying the period context in the interactive Dash dashboard (`src/dashboard.py`), and reviewed team pull requests.

Pull requests:
- feat(dashboard): add checkpoint C footer (branch `feat/dashboard-footer`, reviewed and merged)
- Code review and approval of PR #23 (`docs/checkpoint-c-tino`)

## Provider

Bloomberg APPROVED_SAMPLE was used for the final execution. The LIVE Python hook is not implemented.

## Validation

All analytics, provider, snapshot, and dashboard tests passed (`python -m unittest`).
The CLI (`python src/main.py`) and interactive Dash dashboard (`python src/dashboard.py`) were executed and verified.

## Reproducibility

The final repository was cloned into a new directory. A fresh Python virtual environment was created and the dependencies were installed successfully.
Both the CLI and dashboard were executed.



## Evidence

- 01_final_market_data.png
- 02_dash_dashboard.png
- 03_final_pull_request.png
- 04_reproducible_run.png
