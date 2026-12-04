# Active Lambda — `geoSpatialAPI`

**Last verified:** 2026-12-04  
**Source of truth:** [`docs/DEPLOYMENT_FACTS.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/DEPLOYMENT_FACTS.md) | Tracking: [#47](https://github.com/saayam-for-all/spatial/issues/47)

---

## Overview

`geoSpatialAPI` is the sole **active** AWS Lambda function serving the Saayam Spatial microservice in `us-east-1`.

| Property | Verified Value |
| --- | --- |
| **Function name** | `geoSpatialAPI` |
| **AWS Region** | `us-east-1` |
| **Runtime / Architecture** | Python 3.13 / `x86_64` |
| **Handler** | `lambda_function.lambda_handler` (bridges API Gateway → Flask `app.py` via `serverless_wsgi`) |
| **Layer** | `psycopg2` layer v2 |
| **API Gateway** | `spatial-api` (`vzoydlfqvj`, stage `dev`) — custom domain prefix `/v1/spatial` |
| **IAM Execution Role** | `geoSpatialAPI-role-2xvfn4j0` (currently `AWSLambdaBasicExecutionRole` only) |

---

## Routes Served

| Method | Path (after prefix strip) | API Gateway Authorizer (`spatial-api`, `dev`) | Purpose |
| --- | --- | --- | --- |
| `POST` | `/updateVolunteerLocation` | `COGNITO_USER_POOLS` | Save/update volunteer location (GPS preferred, Nominatim address fallback) |
| `POST` | `/findNearbyVolunteers` | `COGNITO_USER_POOLS` | PostGIS proximity search (`ST_DWithin` / `ST_Distance`) |
| `GET` | `/getVolunteerLocation` | `NONE` (via `ANY /{proxy+}`) | Fetch latest stored location for a `user_id` |

See [`API.md`](https://github.com/saayam-for-all/spatial/blob/test/API.md) and [`docs/INTEGRATION_CONTRACTS.md`](https://github.com/saayam-for-all/spatial/blob/test/docs/INTEGRATION_CONTRACTS.md) for full request/response contracts.

---

## Known Gaps & Follow-Ups

1. **Prefix / CORS drift:** The deployed `lambda_function.py` strips `/dev` & `/v1/spatial` and adds CORS headers, whereas the repo's `lambda_function.py` strips `/dev/spatial/v0.0.1` & `/v1/spatial` without CORS headers. Reconcile before next deployment.
2. **SSM Parameter Store (SP-W1-013):** `geoSpatialAPI` does not read DB credentials from SSM yet. `geoSpatialAPI-role-2xvfn4j0` needs `ssm:GetParameter` and `kms:Decrypt` before migrating off environment variables.
3. **Inactive Lambdas (candidates for admin deletion):**
   - `updatedgeospatialapi` (Python 3.14 / `arm64`, no triggers)
   - `spatial-dev` (Python 3.11 / `x86_64`, Zappa `handler.lambda_handler`, no triggers)
   - `saayam-geo-spatial-lambda` (previously referenced on legacy branch `lambda-ci-test-sudarshan`) — confirmed **not found** in `us-east-1`.
