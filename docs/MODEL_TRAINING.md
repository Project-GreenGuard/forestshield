# Model Training Guide

Training methodology for the ForestShield AI wildfire risk prediction model.

---

## Overview

**Model**: Gradient Boosting Regressor (`sklearn.ensemble.GradientBoostingRegressor`)  
**Model Version**: `v3-ontario-gbr-firms`  
**Target**: Risk score (0–100)  
**Region**: Ontario, Canada  

**Output** (per `predict_risk()` in `inference/predict.py`):
- `risk_score` — float 0–100
- `risk_level` — `"LOW"` / `"MEDIUM"` / `"HIGH"`
- `spread_rate` — estimated fire spread rate (km/h), 0.5–12.0
- `model_version` — e.g. `"v3-ontario-gbr-firms"`
- `risk_factors` — list of human-readable risk reasons
- `recommended_action` — action string for decision support
- `explanation` — natural-language summary of prediction drivers

**Risk Thresholds** (defined in `utils/__init__.py`, aligned with frontend `DataPanel.js`):
| Level  | Score Range |
|--------|-------------|
| LOW    | 0–30        |
| MEDIUM | 31–60       |
| HIGH   | 61–100      |

**Evaluation Metrics** (computed during training):
- RMSE (test set)
- R² (test set)
- 5-fold Cross-Validation RMSE (training set)
- Feature importances

---

## Data

**Source**: NASA MODIS/FIRMS wildfire CSV datasets (2018–2024), stored in `forestshield-ai/data/`.

**Required CSV Columns**: `latitude`, `longitude`, `bright_t31`, `acq_date`, `acq_time`

**Region Filter — Ontario Bounds**:
| Bound   | Value        |
|---------|--------------|
| Min Lat | 41.913319    |
| Max Lat | 56.86895     |
| Min Lon | −95.154327   |
| Max Lon | −74.324722   |

---

## Features (7 Total)

Defined in `utils/__init__.py` as `FEATURE_COLUMNS` — used identically in both training and inference. **Order matters** (must match the column order the model was trained on).

| # | Feature              | Type  | Unit    | Source (Training)                         | Source (Inference)                              |
|---|----------------------|-------|---------|-------------------------------------------|-------------------------------------------------|
| 1 | `temperature`        | float | °C      | `bright_t31` − 273.15, clipped 0–50      | IoT DHT11 sensor, clipped 0–50                  |
| 2 | `humidity`           | float | %       | Synthetically generated per risk tier      | IoT DHT11 sensor, clipped 20–90                  |
| 3 | `lat`                | float | degrees | MODIS `latitude`                           | GPS latitude from sensor payload                 |
| 4 | `lng`                | float | degrees | MODIS `longitude`                          | GPS longitude from sensor payload                |
| 5 | `nearest_fire_dist`  | float | km      | Synthetically generated per risk tier      | Haversine distance to nearest FIRMS pixel (default 100.0) |
| 6 | `month`              | float | 1–12    | Derived from `acq_date`                    | Derived from ISO-8601 `timestamp`                |
| 7 | `hour`               | float | 0–23    | Derived from `acq_time` (÷ 100, floored)  | Derived from ISO-8601 `timestamp`                |

---

## Training Strategy

### Base Data
Real wildfire detections from NASA MODIS/FIRMS are used as the base dataset. Each row represents a confirmed fire pixel with location, time, and thermal brightness data.

### Preprocessing (`train.py → preprocess()`)
1. Drop rows missing any required column.
2. Convert `bright_t31` (Kelvin) to Celsius and clip to 0–50 °C.
3. Extract `month` from `acq_date` and `hour` from `acq_time` (integer ÷ 100, clipped 0–23).

### Supervised Sample Generation
Because the raw MODIS data does not include humidity, nearest fire distance, or a risk score label, these are synthetically generated using a seeded RNG (`np.random.default_rng(42)`) to create three balanced tiers from each base record:

| Tier        | Humidity (%)  | Nearest Fire Dist (km) | Risk Score Label |
|-------------|---------------|------------------------|------------------|
| **High**    | 20–30         | 0.5–8                  | 61–100           |
| **Medium**  | 31–60         | 15–50                  | 31–60            |
| **Low**     | 61–90         | 60–150                 | 0–30             |

All three tiers are concatenated and shuffled (`sample(frac=1, random_state=42)`), producing a balanced supervised dataset where the model learns the relationship between environmental conditions and fire risk.

### What This Means
The model is trained on a **real NASA wildfire dataset with synthetic feature augmentation** for humidity, nearest fire distance, and risk score labels. In production:
- **Temperature and humidity** come from the ESP32 DHT11 sensor
- **Nearest fire distance** is computed live from NASA FIRMS data
- **Month and hour** are derived from the sensor payload timestamp

---

## Training Pipeline (`train.py → main()`)

1. **Load** — Read all CSV files from `data/` directory
2. **Filter** — Keep only Ontario rows using lat/lng bounds
3. **Preprocess** — Convert MODIS fields to feature columns, drop NaNs
4. **Generate samples** — Create high-, medium-, and low-risk tiers with synthetic augmentation
5. **Shuffle** — Randomize row order (seed 42)
6. **Split** — 85% training / 15% test (`train_test_split`, seed 42)
7. **Train** — Fit `GradientBoostingRegressor` on training set
8. **Evaluate** — Compute RMSE, R², and 5-fold CV-RMSE; print feature importances
9. **Save** — Write `risk_model.joblib` and `model_meta.json` to `models/`

---

## Model Configuration

```python
from sklearn.ensemble import GradientBoostingRegressor

model = GradientBoostingRegressor(
    n_estimators=300,
    learning_rate=0.05,
    max_depth=5,
    subsample=0.8,
    min_samples_leaf=4,
    random_state=42,
)
```

---

## Saved Artifacts

Training outputs are saved to `forestshield-ai/models/`:

| File                | Contents |
|---------------------|----------|
| `risk_model.joblib` | Serialized trained model (loaded by `predict.py` at inference) |
| `model_meta.json`   | Model version, hyperparameters, feature columns, risk thresholds, region bounds, training metrics, and feature importances |

---

## Inference (`inference/predict.py`)

### Model Loading
The model is loaded as a **lazy singleton** — loaded once on first call to `predict_risk()` and reused for all subsequent predictions.

### Input Pipeline (`build_feature_vector()`)
Converts a raw sensor payload into the 7-feature dict expected by the model:
- Parses ISO-8601 `timestamp` → `month` and `hour` (falls back to UTC now)
- Defaults `nearestFireDistance` to 100.0 if missing or negative
- Clips `temperature` to 0–50 °C and `humidity` to 20–90%

### Prediction (`predict_risk()`)
1. Load model (singleton).
2. Build NumPy array from features in `FEATURE_COLUMNS` order.
3. Call `model.predict()` and clip output to 0–100.
4. Map score to risk level via `compute_risk_level()`.
5. Estimate spread rate via `estimate_spread_rate()`.
6. Generate AI insights via `generate_ai_insights()`.
7. Return structured result dict.

### Spread Rate Estimation (`estimate_spread_rate()`)
A heuristic combining four weighted factors, output clipped to 0.5–12.0 km/h:

| Factor            | Weight | Derivation                                  |
|-------------------|--------|---------------------------------------------|
| Temperature       | 0.30   | `temp / 50.0`                               |
| Humidity          | 0.25   | `1 − (humidity / 100.0)`                    |
| Risk score        | 0.25   | `risk_score / 100.0`                        |
| Fire proximity    | 0.20   | `1 − (min(distance, 100) / 100.0)`          |

Formula: `spread = 12.0 × (0.30·T + 0.25·H + 0.25·R + 0.20·D)`, clipped to [0.5, 12.0] km/h.

### AI Insights (`generate_ai_insights()`)
Generates human-readable decision-support output based on feature thresholds:

**Risk Factors** (accumulated based on conditions):
- Temperature ≥ 35 °C → "high temperature"; ≥ 28 °C → "elevated temperature"
- Humidity ≤ 30% → "very low humidity"; ≤ 60% → "moderate humidity"; else → "higher humidity conditions"
- Fire distance ≤ 10 km → "active fire detected nearby"; ≤ 50 km → "fire activity within operational range"
- Risk score ≥ 75 → "strong model confidence in severe wildfire conditions"
- Risk score ≥ 45 (and ≤ 2 factors so far) → "moderate environmental risk conditions"

**Recommended Actions**:
| Risk Score | Action |
|------------|--------|
| ≥ 61       | Dispatch emergency responders, monitor evacuation zones, and issue high-priority alerts. |
| ≥ 31       | Increase monitoring, prepare response teams, and watch for changing fire conditions. |
| < 31       | Maintain routine monitoring and continue collecting sensor updates. |

---

## Usage

### Train a New Model

```bash
cd forestshield-ai
python training/train.py
# Optional: custom paths
python training/train.py --data-dir ./data --model-dir ./models
```

### Run Smoke Test

```bash
cd forestshield-ai
python inference/predict.py
```

This runs three hardcoded test payloads (high, medium, low risk) and prints the full prediction output for each.