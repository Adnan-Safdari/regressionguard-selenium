<div align="center">

# RegressionGuard

Automated Selenium regression testing with a CI quality gate and a QA dashboard

[![Regression tests](https://img.shields.io/github/actions/workflow/status/Adnan-Safdari/regressionguard-selenium/selenium-tests.yml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=Regression%20tests)](https://github.com/Adnan-Safdari/regressionguard-selenium/actions/workflows/selenium-tests.yml)
[![Selenium](https://img.shields.io/badge/Selenium-4-43B02A?style=flat-square&logo=selenium&logoColor=white)](https://www.selenium.dev/)
[![Pytest](https://img.shields.io/badge/Pytest-9-0A9EDC?style=flat-square&logo=pytest&logoColor=white)](https://docs.pytest.org/)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

Every commit builds a demo banking app, drives it with Selenium in headless Chrome, applies a quality gate in GitHub Actions, and reports the results on a Streamlit dashboard.

[How It Works](#how-it-works) • [Features](#key-features) • [Screenshots](#screenshots) • [Quick Start](#quick-start) • [Test Coverage](#test-coverage)

*Built for the **Seleniverse 2.0** software-testing hackathon.*

</div>

---

## Overview

RegressionGuard is an automated end-to-end regression testing pipeline for **SecureBank**, a demo online-banking app that lives in the same repository. The app, its tests and the CI pipeline are versioned together, so every commit is tested against its own code.

| Component | What it is |
|---|---|
| **SecureBank** | Next.js banking app: registration, login, accounts, money transfers, transaction history, profile and password management |
| **Test suite** | 33 Selenium + Pytest tests using the Page Object Model: 29 regression tests (6 Critical) plus 4 known-defect tests that fail on purpose |
| **CI pipeline** | GitHub Actions builds and starts the app, runs the suite, uploads the evidence and applies a quality gate |
| **QA Command Center** | Streamlit dashboard with run history, pass-rate trends, bug reports with screenshots, and one-click test runs |

> [!NOTE]
> SecureBank is a demo. No real money, accounts or personal data are involved. All data lives in the browser.

### Why this was built

Built for the **Seleniverse 2.0** hackathon around a familiar QA problem: **manual regression testing doesn't scale.** Every code change means someone re-checking login, transfers, balances and passwords by hand. It's slow, steps get skipped and bugs slip through.

RegressionGuard takes the human out of that loop:

- **No manual test runs.** Every push and pull request runs the full suite automatically in GitHub Actions.
- **Every change is tested against its own code**, not a stale shared environment.
- **Critical breakages are stopped before merge.** A failing login or transfer test fails the PR's check, which blocks the merge when branch protection is on.
- **Failures explain themselves** with a screenshot, the error and a ready-to-file bug report.
- **Tests check the money, not just the message:** exact balances on both sides of a transfer, plus locked, frozen and overdrawn accounts.

---

## How It Works

```mermaid
flowchart LR
    A[Commit / PR] --> B[GitHub Actions]
    B --> C[Build & start<br/>SecureBank]
    C --> D[Pytest + Selenium<br/>headless Chrome]
    D --> E[Evidence<br/>reports · screenshots]
    E --> F{Quality gate}
    F -- no Critical failures --> G[Pass]
    F -- Critical failure --> H[Fail]
    E -- artifact --> I[Streamlit<br/>dashboard]
    I -- trigger run --> B
```

1. A push or pull request to `main` starts the [workflow](.github/workflows/selenium-tests.yml). It also runs nightly and can be started manually.
2. CI builds and starts the exact commit that was pushed, then waits until it responds.
3. Pytest drives headless Chrome through every test. Each test gets a fresh browser, so tests never share state.
4. Results, an HTML report, JUnit XML and failure screenshots are uploaded as an artifact.
5. The [quality gate](testing/scripts/quality_gate.py) fails the pipeline if any Critical test fails, the run crashes, or the pass rate drops below an optional threshold.
6. The dashboard imports each CI run and keeps the history in SQLite, since GitHub deletes artifacts after 30 days.

> [!TIP]
> To make the gate actually block merges, enable branch protection on `main`: **Settings → Branches → Add rule → Require status checks to pass**, and select **Selenium + Pytest (headless Chrome)**.

---

## Key Features

- **Checks the money, not just the message.** Tests read exact integer-cent balances from `data-cents` attributes and verify that the sender is debited, the recipient is credited and the combined total is unchanged.
- **Stable selectors.** Every element the tests use has an `id` and a `data-testid`. Routes, selectors and error messages are fixed in a shared [app contract](testing/APP_CONTRACT.md).
- **Page Object Model.** All selectors live in [`testing/pages/`](testing/pages), so a UI change means editing one file.
- **Explicit waits only.** No `time.sleep()` and no implicit waits. A deliberately slow test user proves it.
- **Evidence on every failure.** A full-page screenshot plus a tracker-ready bug report: steps, expected vs actual, environment, console errors and stack trace.
- **Risk-based quality gate.** Only Critical tests block the pipeline. Everything else is reported without blocking.
- **Run from the dashboard.** Run the suite headless, watch it in a visible Chrome window, or trigger a CI run on GitHub.

---

## Screenshots

### QA Command Center (Streamlit)

<table>
  <tr>
    <td colspan="2"><img src="docs/screenshots/streamlit-dashboard.png" alt="Streamlit dashboard: KPIs, quality gate, charts and failing tests"><p align="center"><sub><b>Dashboard</b>: KPIs, quality gate, pass-rate trend and failures with screenshots</sub></p></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/streamlit-bug-reports.png" alt="Bug reports tab"><p align="center"><sub><b>Bug Reports</b>: steps, expected vs actual, evidence</sub></p></td>
    <td width="50%"><img src="docs/screenshots/streamlit-history.png" alt="History and analytics tab"><p align="center"><sub><b>History & Analytics</b>: trends and flaky/slow tests</sub></p></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/streamlit-test-management.png" alt="Test management tab"><p align="center"><sub><b>Test Management</b>: filterable test-case catalogue</sub></p></td>
    <td width="50%"><img src="docs/screenshots/streamlit-execution-details.png" alt="Execution details tab"><p align="center"><sub><b>Execution Details</b>: per-run results, tracebacks, downloads</sub></p></td>
  </tr>
</table>

### SecureBank (app under test)

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/login.png" alt="SecureBank login page"><p align="center"><sub><b>Login</b></sub></p></td>
    <td width="50%"><img src="docs/screenshots/dashboard.png" alt="SecureBank dashboard"><p align="center"><sub><b>Dashboard</b></sub></p></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/screenshots/transfer-success.png" alt="Successful money transfer"><p align="center"><sub><b>Money transfer with updated balances</b></sub></p></td>
  </tr>
</table>

---

## Requirements

- Node.js 20.9+ and npm
- Python 3.12
- Google Chrome (Selenium Manager downloads the matching driver)

---

## Quick Start

**1. Start SecureBank**

```bash
npm install
npm run build && npm start        # http://localhost:3000
```

Sign in with `standard_user` / `bank_sauce`, or register a new customer.

**2. Run the tests**

```bash
cd testing
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt

.venv/bin/pytest                          # all 33 tests (4 known defects fail by design)
.venv/bin/pytest -m "not known_defect"    # 29 regression tests only
.venv/bin/pytest -m critical              # 6 Critical tests
HEADLESS=0 .venv/bin/pytest -k transfer   # watch the transfer tests in Chrome
```

Reports are written to `testing/reports/` (`report.html`, `results.json`, `junit.xml`, screenshots).

**3. Open the dashboard**

```bash
cd dashboard
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
cd .. && dashboard/.venv/bin/streamlit run dashboard/app.py   # http://localhost:8501
```

<details>
<summary><b>Configuration (.env)</b></summary>

```bash
cp .env.example .env
```

| Variable | Default | Used by |
|---|---|---|
| `GITHUB_TOKEN` | — | Dashboard: sync CI results and trigger runs |
| `GITHUB_REPOSITORY` | `Adnan-Safdari/regressionguard-selenium` | Dashboard |
| `BASE_URL` | `http://localhost:3000` | Tests and dashboard |
| `HEADLESS` | `1` | Tests (`0` opens a visible browser) |

The token is only needed for **Sync from GitHub** and **Trigger CI run**. Create a [fine-grained token](https://github.com/settings/personal-access-tokens/new) for this repository with **Actions: Read and write**. `.env` is git-ignored.

</details>

---

## Test Coverage

| Module | Tests | Covers |
|---|---|---|
| Open Application | 3 | App loads, login controls present, unknown URL returns 404 |
| Create Account | 5 | Valid registration, required fields, invalid email, weak password, duplicate email |
| Money Transfer | 8 | Balances on both sides, insufficient funds, unknown recipient, zero/negative amounts, history, frozen account |
| Authentication | 4 | Valid login, wrong password, locked user, slow-loading user |
| Logout | 2 | Logout, protected pages blocked afterwards |
| Profile | 3 | Update persists, invalid email, required fields |
| Change Password | 4 | Full flow, wrong current password, mismatch, weak new password |
| Known Defects | 4 | Requirements the app doesn't meet yet, so these fail on purpose and appear as bug reports |

The full catalogue (objectives, preconditions, steps, expected results) is in [`testing/test_cases.json`](testing/test_cases.json).

### Test users

All seeded users share the password `bank_sauce`.

| Username | Behaviour |
|---|---|
| `standard_user` | Full access, two funded accounts |
| `locked_user` | Login is rejected |
| `frozen_user` | Every transfer is rejected |
| `overdraft_user` | Starts with a negative balance |
| `slow_user` | Every page loads after a 2.5 s delay |

---

## Catching a Regression

1. Introduce a bug on a branch in [`lib/bankStorage.js`](lib/bankStorage.js):
   ```js
   to.balance += cents - 100; // recipient loses $1
   ```
2. Open a pull request. CI runs automatically.
3. `SB-TR-01` fails because the recipient has $5,499.00 instead of $5,500.00. The screenshot is captured and the quality gate fails the PR's check, which blocks the merge when branch protection is on.
4. Revert the change and push. CI goes green and the dashboard marks the test as *Recovered*.

---

## Project Structure

```
.
├── app/(bank)/bank/       SecureBank pages
├── lib/bankStorage.js     Data layer, seeded users, business rules
├── testing/               Selenium + Pytest suite
│   ├── pages/             Page objects
│   ├── tests/             One file per module
│   ├── test_data/         Users, transfers, expected messages
│   ├── utils/             Results plugin, screenshots
│   └── APP_CONTRACT.md    Routes, selectors, messages, report schema
├── dashboard/             Streamlit QA Command Center
├── .github/workflows/     CI pipeline
└── docs/                  Project brief, screenshots
```

---

## Limitations

- SecureBank has no backend. Data lives in browser storage and resets with each new browser profile.
- Only Chrome is automated.
- Loans and admin views from the original brief are not implemented.

---

## Acknowledgements

The repository was first scaffolded from [QA Playground](https://github.com/kundalik-qalogs/qa-playground) to reuse its bank demo. That demo didn't fit the hackathon requirements, so SecureBank, the tests, the pipeline and the dashboard were written from scratch.

---

## License

Licensed under the MIT License. See [LICENSE](LICENSE).

---

<div align="center">

Made by Adnan Safdari

</div>
