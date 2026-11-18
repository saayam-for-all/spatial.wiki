# Saayam Spatial Service — Engineering Wiki

The **Spatial** repository houses the geospatial microservice for **Saayam**, responsible for storing user and volunteer locations and querying nearby volunteers.

> **Branch Policy Notice:** **`test`** is the default integration branch. All feature, fix, documentation, and CI work must branch from `test` and target `test` in pull requests. Refer to [`docs/BRANCHES.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/BRANCHES.md) for the complete branching and promotion policy.

---

## 1. Quick Start (Local Setup)

1. **Clone the repository and switch to `test`:**
   ```bash
   git clone https://github.com/saayam-for-all/spatial.git
   cd spatial
   git switch test
   ```

2. **Create a virtual environment and install dependencies:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt -r requirements-dev.txt
   ```

3. **Run the test baseline:**
   ```bash
   pytest test_app.py test_api_security.py
   ```
   *(Note: `test_location.py` is deprecated and tracked for replacement in Issue #38. See [`docs/testing/BASELINE_W1.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/testing/BASELINE_W1.md) for details.)*

---

## 2. New Joinee Onboarding & First-Week Tasks

### Day 1: Environment & Orientation
- [ ] Confirm read/write access to `saayam-for-all/spatial`.
- [ ] Complete the **Quick Start** steps above and verify that `pytest` passes locally.
- [ ] Review the core repository documentation:
  - [`docs/BRANCHES.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/BRANCHES.md) — Branch roles (`test` → `dev` → `main`) and promotion workflow
  - [`docs/DEPLOYMENT_FACTS.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/DEPLOYMENT_FACTS.md) — AWS, Lambda, Cognito, and SSM configuration
  - [`docs/testing/BASELINE_W1.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/testing/BASELINE_W1.md) — Current test coverage and baseline

### Day 2–3: Codebase & Workflow Familiarization
- [ ] Review the repository structure (Section 4) to understand the separation between the Flask API, AWS Lambda handlers, and the geospatial database layer.
- [ ] Follow the standard branch naming convention when starting work:
  - `fix/SP-<id>` | `feature/SP-<id>` | `docs/SP-<id>` | `ci/SP-<id>`

### Week 1: Starter Tasks
1. **Select an issue:** Browse [open issues](https://github.com/saayam-for-all/spatial/issues) for `good first issue`, `documentation`, or `SP-W1-*` items and comment to claim one.
2. **Branch from `test`:**
   ```bash
   git fetch origin && git switch test && git pull
   git switch -c fix/SP-your-task
   ```
3. **Validate locally:** Run `pytest test_app.py test_api_security.py` and ensure no secrets, credentials, or `.env` files are staged.
4. **Open a Pull Request:** Target **`test`** (never `dev` or `main` unless explicitly requested by the Team Lead), reference the issue (e.g., `Closes #123`), and request a peer review.

---

## 3. Knowledge Base & Reference Docs

| Resource | Purpose |
| --- | --- |
| [`docs/BRANCHES.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/BRANCHES.md) | Branching strategy, PR rules, and Team Lead promotion checklist |
| [`docs/DEPLOYMENT_FACTS.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/DEPLOYMENT_FACTS.md) | AWS infrastructure, Lambda, Cognito, and SSM details |
| [`docs/testing/BASELINE_W1.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/testing/BASELINE_W1.md) | Test baseline, active suites, and known test debt |
| [Error Codes & Messages](Error-Codes-&-Messages) | Service error codes and response definitions |
| [Minutes Of Weekly Meetings](Minutes-Of-Weekly-Meetings-%E2%80%90-Spatial-Team) | Spatial team weekly sync notes |

---

## 4. Project Structure

- `app.py` — Flask application and HTTP route definitions
- `lambda_function.py`, `put_user_location.py`, `get_user_location.py`, `get_volunteer_location.py`, `find_nearest_volunteers.py` — AWS Lambda handlers
- `location.py` — Core geospatial and database location logic
- `sql_query.py` — SQL query definitions
- `config.py`, `util.py` — Configuration management and shared utilities
- `test_app.py`, `test_api_security.py`, `test_location_write.py` — Active unit and security test suites
- `requirements.txt`, `requirements-dev.txt` — Runtime and development/test dependencies
