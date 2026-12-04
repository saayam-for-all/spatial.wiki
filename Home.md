# Saayam Spatial Service — Engineering Wiki

The **Spatial** repository houses the geospatial microservice for **Saayam**, responsible for storing volunteer locations in PostgreSQL + PostGIS and finding nearby volunteers for in-person help requests.

> **Branch Policy Notice:** **`test`** is the default integration branch. All feature, fix, documentation, and CI work must branch from `test` and target `test` in pull requests. See [Branch Policy](Branch-Policy) and [`docs/BRANCHES.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/BRANCHES.md).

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

3. **Run the hermetic unit test suite (matches `Spatial CI`):**
   ```bash
   python -m pytest -v -m "not integration"
   ```
   *(139 unit, security, contract, and regression tests pass in CI. The 3 DB-backed PostGIS integration tests in `test_integration_db.py` require a local PostGIS instance set up with `tests/sql/setup_local.sql` and run via `python -m pytest -v -m integration`. See [`docs/testing/REGRESSION_W2.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/testing/REGRESSION_W2.md).)*

---

## 2. New Joinee Onboarding & First-Week Tasks

### Day 1: Environment & Orientation
- [ ] Confirm read/write access to `saayam-for-all/spatial`.
- [ ] Complete the **Quick Start** steps above and verify that `python -m pytest -v -m "not integration"` passes locally.
- [ ] Review the core repository and wiki documentation:
  - [Branch Policy](Branch-Policy) / [`docs/BRANCHES.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/BRANCHES.md) — Branch roles (`test` → `dev` → `main`) and promotion workflow
  - [Active Lambda — `geoSpatialAPI`](Active-Lambda-geoSpatialAPI) / [`docs/DEPLOYMENT_FACTS.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/DEPLOYMENT_FACTS.md) — Verified AWS Lambda, API Gateway, Cognito, and IAM/SSM facts
  - [`API.md`](https://github.com/saayam-for-all/spatial/blob/test/API.md) & [`docs/INTEGRATION_CONTRACTS.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/INTEGRATION_CONTRACTS.md) — Endpoint contracts, defaults, and database schema
  - [`docs/testing/REGRESSION_W2.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/testing/REGRESSION_W2.md) — Current CI & regression test coverage

### Day 2–3: Codebase & Workflow Familiarization
- [ ] Review the repository structure (Section 4) to understand the active Flask/Lambda path (`lambda_function.py` → `app.py`) vs legacy standalone Lambda files.
- [ ] Follow the standard branch naming convention when starting work:
  - `fix/SP-<id>` | `feature/SP-<id>` | `docs/SP-<id>` | `ci/SP-<id>`

### Week 1: Starter Tasks
1. **Select an issue:** Browse [open issues](https://github.com/saayam-for-all/spatial/issues) for `good first issue`, `documentation`, or active sprint items and comment to claim one.
2. **Branch from `test`:**
   ```bash
   git fetch origin && git switch test && git pull
   git switch -c fix/SP-your-task
   ```
3. **Validate locally:** Run `python -m pytest -v -m "not integration"` and ensure no secrets, credentials, or `.env` files are staged.
4. **Open a Pull Request:** Target **`test`** (never `dev` or `main` unless explicitly requested by the Team Lead), reference the issue (e.g., `Closes #123`), verify `Spatial CI` passes, and request a peer review.

---

## 3. Knowledge Base & Reference Docs

| Resource | Purpose |
| --- | --- |
| [Active Lambda — `geoSpatialAPI`](Active-Lambda-geoSpatialAPI) | Verified live AWS Lambda, API Gateway (`spatial-api`), Cognito, and IAM summary |
| [Branch Policy](Branch-Policy) | Branch roles (`test` / `dev` / `main`), engineer workflow, and Team Lead promotion checklist |
| [Error Codes & Messages](Error-Codes-&-Messages) | Full `SAAYAM-10001`–`10011` and `SAAYAM-10500`–`10502` error catalog |
| [`API.md`](https://github.com/saayam-for-all/spatial/blob/test/API.md) | Endpoint reference, request/response examples, and defaults |
| [`docs/INTEGRATION_CONTRACTS.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/INTEGRATION_CONTRACTS.md) | Cross-service HTTP and PostGIS database contracts |
| [`docs/DEPLOYMENT_FACTS.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/DEPLOYMENT_FACTS.md) | Full AWS inventory, open checklists, and sprint tracking |
| [`docs/BRANCHES.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/BRANCHES.md) | Canonical repo copy of branch policy and branch alignment status |
| [`docs/BRANCH_INVENTORY.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/BRANCH_INVENTORY.md) | Remote branch inventory and merge status vs `origin/test` |
| [`docs/MATCHING_IMPROVEMENTS.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/MATCHING_IMPROVEMENTS.md) | Nearby-volunteer matching limitations and phased design proposal (SP-W2-009) |
| [`docs/testing/REGRESSION_W2.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/testing/REGRESSION_W2.md) | Week 2 CI & regression test results (139 passed, 3 integration deselected) |
| [`docs/testing/BASELINE_W1.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/testing/BASELINE_W1.md) | Week 1 initial testing baseline snapshot |
| [Minutes Of Weekly Meetings](Minutes-Of-Weekly-Meetings-%E2%80%90-Spatial-Team) | Spatial team weekly sync notes |

---

## 4. Project Structure

- **Active HTTP / Lambda path:**
  - `lambda_function.py` — Active AWS Lambda entry point for `geoSpatialAPI` (`serverless_wsgi`)
  - `app.py` — Flask routes (`/updateVolunteerLocation`, `/findNearbyVolunteers`, `/getVolunteerLocation`)
  - `location.py` — Nominatim geocoding, DB connection, and PostGIS write/search helpers
  - `get_volunteer_location.py` — Latest volunteer location DB lookup
  - `sql_query.py` & `sql/find_nearest_volunteers.sql` — Parameterized SQL builders, `DB_SCHEMA` validation, and proximity query
  - `config.py`, `util.py` — Environment config, validation constants, `SAAYAM-*` errors, and shared helpers
- **Legacy standalone handlers (inactive in `us-east-1`, pending frontend verification before removal):**
  - `put_user_location.py`, `get_user_location.py`, `find_nearest_volunteers.py`
- **Test suites:**
  - `test_app.py` — Flask route unit tests (24)
  - `test_api_security.py` — Secret non-logging, nearby-search validation, and GET error code tests (46)
  - `test_configured_schema.py` — `DB_SCHEMA` validation and parameterized SQL tests (28)
  - `test_location.py` — PostGIS search regression, distance, and Nominatim geocoding tests (12)
  - `test_contract_webapp.py`, `test_contracts.py` — Client payload, HTTP, and Lambda path-stripping contract tests (22)
  - `test_location_write.py`, `test_location_search.py` — DB write rollback and search helper tests (7)
  - `test_integration_db.py`, `tests/sql/setup_local.sql` — PostGIS DB-backed integration tests (3, `@pytest.mark.integration`)
- **Configuration & CI:**
  - `.github/workflows/ci.yml`, `pytest.ini`, `.env.example`, `requirements.txt`, `requirements-dev.txt`
