# ESILV MarketPulse

MarketPulse is the final project for the ESILV A4 module **Python, Git and
Linux** (group G02, team T92). It compares Apple (AAPL) with the S&P 500
(SP500) over the same one-month, daily observation window.

The project is at the TD12 release stage. The command-line interface and the
Dash dashboard consume the same market snapshot, so acquisition, alignment
and financial calculations are performed once.

## Result

MarketPulse:

- acquires AAPL and SP500 observations from an authorised provider mode;
- aligns both series on their common dates;
- calculates instrument return, benchmark return and relative performance;
- normalises both aligned series to base 100;
- presents the same result in the terminal and in an interactive dashboard.

The dashboard includes:

- instrument, benchmark and relative-performance KPI cards;
- the actual common observation count and date range;
- a base-100 comparison chart;
- light and dark themes;
- a control to show or hide the benchmark without changing the snapshot.

## Provider modes

The default and reproducible final mode is:

~~~text
Bloomberg stage - APPROVED_SAMPLE
~~~

It uses the authorised sample in
data/sample/bloomberg_reference_sample.json. It is not evidence of a live
Bloomberg API connection.

Yahoo Finance is also supported through yfinance and requires network access:

~~~bash
python src/main.py Yahoo
~~~

The Bloomberg LIVE hook is intentionally not implemented. It raises
NotImplementedError unless a future implementation is added in an authorised
Bloomberg API environment. A Splashtop or Terminal session alone does not
provide Python API access.

## Project structure

~~~text
src/
├── main.py                  # shared snapshot and CLI
├── analytics.py             # alignment and financial calculations
├── dashboard.py             # Dash presentation and interactions
└── providers/
    ├── yahoo_provider.py
    └── bloomberg_provider.py

data/sample/                 # reproducible teaching data
tests/                       # snapshot, dashboard and provider validation
evidence/                    # individual checkpoint evidence
~~~

## Installation

Prerequisites:

- Git;
- Python 3;
- internet access for dependency installation and Yahoo Finance validation.

From a fresh clone:

~~~bash
git clone https://github.com/romainduale/esilv-marketpulse-starter-g02-t92.git
cd esilv-marketpulse-starter-g02-t92
python -m venv .venv
~~~

Activate the environment on macOS or Linux:

~~~bash
source .venv/bin/activate
~~~

Activate it from Git Bash on Windows:

~~~bash
source .venv/Scripts/activate
~~~

Install the direct dependencies:

~~~bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip check
~~~

## Run the application

Run the CLI in the default APPROVED_SAMPLE mode:

~~~bash
python src/main.py
~~~

Run the dashboard:

~~~bash
python src/dashboard.py
~~~

Then open [http://127.0.0.1:8050](http://127.0.0.1:8050).

## Validation

The deterministic validation covers analytics, Bloomberg sample
normalisation, provider modes, snapshot edge cases, CLI/Dash consistency and
the four dashboard states (dark/light with the benchmark shown/hidden):

~~~bash
python -m tests.test_analytics
python -m tests.test_bloomberg_provider
python -m tests.test_bloomberg_modes
python -m unittest tests.test_market_snapshot tests.test_dashboard -v
~~~

The live Yahoo Finance check is separate because it depends on an external
service:

~~~bash
python -m tests.test_yahoo_provider
~~~

## Evidence and contributions

Individual evidence follows the filenames defined in the
[checkpoint contract](docs/04_CHECKPOINTS_AND_EVIDENCE.md). Romain Duale's
Checkpoint A, B and C packages are under evidence/checkpoint-*/romainduale/;
the [Checkpoint C README](evidence/checkpoint-c/romainduale/README.md)
documents the final provider, dashboard, Pull Request and clean-run evidence.

The final integration is present on main:

- PR #16 integrated the shared snapshot and initial Dash application;
- PR #18 completed the interactive dashboard and validation;
- PR #19 finalised the TD12 release documentation and dependencies.

Team members and repository details are listed in [TEAM.md](TEAM.md).

## Reference documents

- [Student onboarding](docs/01_STUDENT_ONBOARDING.md)
- [Checkpoint and evidence contract](docs/04_CHECKPOINTS_AND_EVIDENCE.md)
- [Bloomberg field mapping](docs/BLOOMBERG_FIELD_MAPPING.md)
- [Lab index](docs/labs/README.md)
- [Advanced topics](docs/advanced/README.md)
- [Contribution guide](CONTRIBUTING.md)

## Security

Do not commit passwords, tokens, private keys, Bloomberg credentials or
personal identifiers. Keep provider labels truthful: APPROVED_SAMPLE must
never be presented as LIVE.
