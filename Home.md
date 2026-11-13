# Welcome to the Spatial Wiki

This repository contains the geospatial microservice for **Saayam** (storing volunteer locations and finding nearby volunteers).

> **Note:** For the latest architecture, branch policy, and test baseline, always refer to the **`dev`** branch.

---

## Quick Onboarding (New Engineers)

1. **Clone & checkout `dev`:**
   ```bash
   git clone https://github.com/saayam-for-all/spatial.git
   cd spatial
   git checkout dev
   ```
   All new work should branch from `dev` and open PRs targeting `dev`. See [`docs/BRANCHES.md`](https://github.com/saayam-for-all/spatial/blob/dev/docs/BRANCHES.md) for the full branch policy.

2. **Set up your virtual environment & dependencies:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt -r requirements-dev.txt
   ```

3. **Run the current test baseline:**
   ```bash
   pytest test_app.py test_api_security.py
   ```
   *(Note: `test_location.py` is obsolete and tracked for replacement in [Issue #38](https://github.com/saayam-for-all/spatial/issues/38). See [`docs/testing/BASELINE_W1.md`](https://github.com/saayam-for-all/spatial/blob/dev/docs/testing/BASELINE_W1.md) for details.)*

---

## Key Repository Docs (on `dev`)

* **Branch & PR Policy:** [`docs/BRANCHES.md`](https://github.com/saayam-for-all/spatial/blob/dev/docs/BRANCHES.md)
* **AWS & Deployment Facts:** [`docs/DEPLOYMENT_FACTS.md`](https://github.com/saayam-for-all/spatial/blob/dev/docs/DEPLOYMENT_FACTS.md)
* **Week 1 Test Baseline:** [`docs/testing/BASELINE_W1.md`](https://github.com/saayam-for-all/spatial/blob/dev/docs/testing/BASELINE_W1.md)

## Current Project Structure

* `app.py` — Flask application and route definitions
* `location.py` — Core geospatial & DB location logic
* `config.py` — Configuration settings
* `sql_query.py` — SQL queries
* `test_app.py` — API unit tests
* `test_api_security.py` — Security regression tests
* `requirements.txt` & `requirements-dev.txt` — Runtime and test dependencies
