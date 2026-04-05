# ForestShield — API documentation

**Last updated:** April 2026.

## Base URLs

| Environment | Base URL pattern |
|-------------|------------------|
| Local (Docker) | `http://localhost:5001/api` — map `REACT_APP_API_URL` to this in Create React App |
| AWS (API Gateway) | `https://{api-id}.execute-api.{region}.amazonaws.com/{stage}/api` — e.g. production **`…/prod/api`** |

Frontend code appends paths such as `/sensors` to the base (no duplicate `/api`).

## REST endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/sensors` | Latest row per `deviceId` (merged public fields) |
| GET | `/sensor/{id}` | Latest row for one device |
| GET | `/risk-map` | Points from last 24h for map visualization |
| GET | `/nasa-fires` | VIIRS-based hotspots (needs **`NASA_MAP_KEY`** on API Lambda). **Dashboard map** polls this and draws orange **`CircleMarker`**s (toggle “NASA FIRMS”). |
| POST | `/ingest` | **Local Flask only** — runs `process_sensor_data` with JSON body (simulates IoT) |

## Sensor JSON shape (typical)

Field names match DynamoDB / API responses:

| Field | Type | Notes |
|-------|------|--------|
| `deviceId` | string | Partition key |
| `timestamp` | string | ISO 8601, range key |
| `temperature`, `humidity` | number | |
| `lat`, `lng` | number | |
| `riskScore` | number | 0–100 scale |
| `riskLevel` | string | `LOW` \| `MEDIUM` \| `HIGH` |
| `spreadRateKmh` | number | From Cloud Run or heuristic |
| `nearestFireDistance` | number | km; **`-1`** if unknown |
| `riskFactors` | string[] | Driving factors e.g. `["moderate humidity"]` |
| `recommendedAction` | string | Decision-support text based on risk level |
| `explanation` | string | Human-readable summary of risk drivers |

**Naming:** Use **`nearestFireDistance`** (not `nearestFireKm`) end-to-end.

## Processing Lambda (not HTTP from browser)

- Triggered by **IoT Core** (and test invokes). Body is JSON with at least `deviceId`, `temperature`, `humidity`, `lat`, `lng`, optional `timestamp`.

## Operations (AWS, shipped)

- **DLQ:** SQS queue (e.g. **`wildfire-sensor-pipeline-dlq`**) for failed **processing** Lambda async invokes and (when configured) **IoT rule** error actions — inspect messages for bad payloads.
- **Alarms:** CloudWatch **errors**, **throttles**, **duration p95** on **`wildfire-process-sensor-data`** and **`wildfire-api-handler`**, plus **DLQ depth** (`ApproximateNumberOfMessagesVisible ≥ 1`). 7 alarms total. Diagram-level summary: **`ARCHITECTURE.md`**; re-run checks: **`PRODUCTION_VERIFICATION.md`**.

## Environment variables (summary)

**Processing Lambda (`process_sensor_data`):**

- `DYNAMODB_TABLE` — required in AWS
- `NASA_MAP_KEY` — optional; enables FIRMS area CSV (Canada-wide bbox for risk scoring), else country CSV
- `CLOUD_RUN_PREDICT_URL` — optional; full URL to `POST /predict`
- `CLOUD_RUN_TIMEOUT_SEC` — optional; default short; increase if Cloud Run is slow

**API Lambda (`api_handler`):**

- `DYNAMODB_TABLE`
- `NASA_MAP_KEY` — for `/api/nasa-fires`

**Local Docker (`docker-compose`):** see `forestshield-backend/.env.example`.

## GitHub Actions (frontend build)

`REACT_APP_API_URL` is set from repository secret **`PRODUCTION_API_URL`** (or staging equivalent). Update the secret and **re-run deploy** after changing the API base.

## Production verification

After deploy, run the automated suite from the monorepo root (see **[PRODUCTION_VERIFICATION.md](./PRODUCTION_VERIFICATION.md)**):

- **`scripts/verify-production.sh`** — API JSON + CORS + optional AWS (Lambda DLQ, IoT error action, alarms) + local `npm run build` + `terraform validate`.
- **`scripts/check-prod-health.sh`** — quick loop on `/sensors` and `/nasa-fires` only.

Use **GET** (not HEAD) when manually checking CORS headers on API Gateway.
