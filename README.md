# India 3,678 Cities Weather & CPCB AQI Dataset

[![Schedule](https://img.shields.io/badge/Updates-Every%202%20Hours-0ea5e9?style=for-the-badge)](https://github.com/trowa-lab/india-weather-aqi-dataset/actions)
[![Coverage](https://img.shields.io/badge/Cities-3%2C678%20Indian%20Cities-10b981?style=for-the-badge)](#coverage--scale)
[![History](https://img.shields.io/badge/Window-365%20Days%20Rolling-f59e0b?style=for-the-badge)](#coverage--scale)
[![Format](https://img.shields.io/badge/Format-Hive%20Parquet%20%26%20CSV-6366f1?style=for-the-badge)](#storage-layout)
[![License](https://img.shields.io/badge/License-CC0%201.0-lightgrey?style=for-the-badge)](https://creativecommons.org/publicdomain/zero/1.0/)

> A continuously updated, ready-to-model environmental dataset covering **3,678 Indian cities** with **1 year of rolling hourly & daily weather and air quality observations**, engineered ML features, and official **Indian CPCB National Air Quality Index (NAQI)** categories.

---

## Coverage & Scale

| Metric | Value |
| :--- | :--- |
| **Cities Covered** | **3,678** Indian cities & towns (population ≥ 15,000, GeoNames `cities15000`) |
| **Temporal Resolution** | **Hourly** (`data.parquet`) and **Daily** (`data.parquet` & `data.csv`) |
| **Historical Window** | **365 days rolling** (automatically pruned & refreshed) |
| **Update Cadence** | Every **2 hours** (automated via GitHub Actions) |
| **Total Features** | **39 engineered columns** (location, pollutants, weather, CPCB AQI, temporal, cyclical, rolling) |
| **Data Sources** | Open-Meteo Archive, Forecast & Air Quality APIs (with `api.met.no` & OpenAQ v3 fallbacks) |
| **Timezone** | `Asia/Kolkata` (IST) |

---

## Quick Usage

### Hugging Face `datasets`
```python
from datasets import load_dataset

# Load hourly observations (default config)
hourly = load_dataset("trowa-lab/india-weather-aqi-dataset", name="hourly", split="train")

# Load daily aggregated summaries
daily = load_dataset("trowa-lab/india-weather-aqi-dataset", name="daily", split="train")
```

### `pandas`
```python
import pandas as pd

df = pd.read_parquet(
    "hf://datasets/trowa-lab/india-weather-aqi-dataset/hourly/year=2026/month=12/data.parquet"
)
print(df[["city", "timestamp", "temperature_2m", "pm2_5", "cpcb_aqi", "aqi_category"]].head())
```

### `duckdb`
```sql
SELECT
    city,
    ROUND(AVG(cpcb_aqi), 1) AS avg_aqi,
    ROUND(AVG(temperature_2m), 1) AS avg_temp_c
FROM read_parquet('hf://datasets/trowa-lab/india-weather-aqi-dataset/hourly/year=2026/month=12/data.parquet')
GROUP BY city
ORDER BY avg_aqi DESC
LIMIT 10;
```

---

## Storage Layout

Data is organized in clean, **Hive-partitioned** folders for fast filtering and lazy loading:

```text
dataset_root/
├── hourly/
│   └── year=YYYY/
│       └── month=MM/
│           └── data.parquet
├── daily/
│   └── year=YYYY/
│       └── month=MM/
│           ├── data.parquet
│           └── data.csv
└── metadata/
    ├── cities.csv
    ├── dataset_summary.json
    └── backfill_checkpoint.json
```

---

## Feature Schema (39 Columns)

| Category | Columns | Description |
| :--- | :--- | :--- |
| **Location** | `city`, `state_code`, `lat`, `lon` | City name, GeoNames admin1 code, and WGS84 coordinates |
| **Air Quality** | `pm2_5`, `pm10`, `no2`, `co`, `co_mg_m3`, `ozone` | Pollutant concentrations (µg/m³, plus CO in mg/m³ for CPCB) |
| **Weather** | `temperature_2m`, `relative_humidity`, `wind_speed_10m`, `precipitation` | 2m temperature (°C), RH (%), 10m wind speed, precipitation (mm) |
| **CPCB AQI** | `aqi_sub_pm2_5`, `aqi_sub_pm10`, `aqi_sub_no2`, `aqi_sub_ozone`, `aqi_sub_co`, `cpcb_aqi`, `aqi_category`, `dominant_pollutant` | Sub-indices, overall NAQI, official category, and dominant pollutant |
| **Temporal** | `timestamp`, `date`, `year`, `month`, `day`, `hour`, `day_of_week`, `is_weekend`, `season` | IST timestamp, calendar fields, and Indian meteorological season |
| **Cyclical** | `hour_sin`, `hour_cos`, `month_sin`, `month_cos` | Sine/cosine encodings for ML & time-series models |
| **24h Rolling** | `pm2_5_24h_avg`, `pm10_24h_avg`, `temp_24h_avg`, `aqi_24h_avg` | Per-city 24-hour rolling means |

---

## Indian CPCB AQI Categories

| AQI Range | Category | Health Impact |
| :--- | :--- | :--- |
| `0 – 50` | **Good** | Minimal impact |
| `51 – 100` | **Satisfactory** | Minor breathing discomfort to sensitive people |
| `101 – 200` | **Moderate** | Breathing discomfort to people with lung, asthma & heart conditions |
| `201 – 300` | **Poor** | Breathing discomfort to most people on prolonged exposure |
| `301 – 400` | **Very Poor** | Respiratory illness on prolonged exposure |
| `401 – 500+` | **Severe** | Affects healthy people; serious impact on those with existing diseases |

---

## Use Cases
- **AQI & PM2.5 Forecasting**: Multivariate time-series modeling with cyclical and lag/rolling features
- **Weather × Pollution Analysis**: Correlation between wind speed, humidity, rain washout, and particulate levels
- **Regional & Seasonal Dashboards**: Winter smog spikes, monsoon cleansing, and city-level rankings across India
- **Spatial Modeling**: Interpolation and graph-based forecasting across 3,678 coordinates

---

## Links & Attribution
- **Pipeline Source Code**: [trowa-lab/india-weather-aqi-dataset](https://github.com/trowa-lab/india-weather-aqi-dataset)
- **City Coordinates**: [GeoNames `cities15000`](https://download.geonames.org/export/dump/)
- **Weather & Air Quality**: [Open-Meteo](https://open-meteo.com/), [MET Norway (`api.met.no`)](https://api.met.no/), [OpenAQ](https://openaq.org/)
- **License**: [CC0 1.0 Universal (Public Domain)](https://creativecommons.org/publicdomain/zero/1.0/)
