# Checkpoint C - Romain Duale

**Status:** COMPLETE

## Student

- Name: Romain Duale
- GitHub: [@romainduale](https://github.com/romainduale)

## Contribution and integration status

- Pull Request #11: Bloomberg APPROVED_SAMPLE provider implementation by
  @romainduale, merged into main.
- Pull Request #16: shared market snapshot and initial Dash integration,
  reviewed by @romainduale and merged into main.
- Pull Request #18: interactive TD11 dashboard and validation, merged into
  main.
- Pull Request #19: TD12 release documentation and reproducible dependency
  set, merged into main.

The Checkpoint C screenshots were captured while Pull Request #16 was still
open at commit ebe1e67. They truthfully record the real state used for the
individual validation. The corresponding implementation and its follow-up
improvements are now integrated into main.

## Work completed

- Verified the final AAPL/SP500 market snapshot for one month at Daily
  frequency.
- Verified the Dash KPI cards and normalised base-100 comparison chart.
- Reproduced the CLI and dashboard from a fresh clone of the Pull Request #16
  branch.
- Reviewed the snapshot and dashboard integration and requested targeted
  snapshot tests and clean-start documentation.
- Kept the provider label truthful: all captured Bloomberg-stage executions
  use APPROVED_SAMPLE, not LIVE.

## Evidence

- 01_final_market_data.png - final AAPL/SP500 output in APPROVED_SAMPLE mode.
- 02_dash_dashboard.png - running local Dash dashboard with the required KPI
  values and base-100 chart.
- 03_final_pull_request.png - merged personal Pull Request #11.
- 04_reproducible_run.png - fresh-clone install, CLI run, dependency check and
  Dash HTTP validation.

All four filenames match the official Checkpoint C evidence contract.
