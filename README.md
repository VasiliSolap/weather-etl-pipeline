# 🌦️ Weather ETL Pipeline

An end-to-end ETL pipeline that fetches hourly weather forecasts, classifies running conditions using **GPT-4o-mini**, and stores results in **Azure Blob Storage**. Orchestrated with Prefect.

**Author:** Vasili Solap

---

## Pipeline Architecture

```
Extract                    Transform                      Load
──────────────────         ──────────────────────         ──────────────────────
Open-Meteo API        →    GPT-4o-mini classifies    →    Azure Blob Storage
7-day hourly forecast      each hour as:                  pipeline-data/
(temp + precipitation)     good / marginal / bad          final/{date}/weather_etl.json
```

---

## How It Works

**Extract** — fetches 7-day hourly forecast (temperature + precipitation) from the free Open-Meteo API for any coordinates.

**Transform** — sends each hourly record to GPT-4o-mini with a prompt that classifies running conditions as `good`, `marginal`, or `bad`.

**Load** — serializes enriched records as JSON and uploads to Azure Blob Storage using `DefaultAzureCredential` (no hardcoded secrets).

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Open-Meteo API | Free weather forecast data |
| OpenAI GPT-4o-mini | LLM classification |
| Azure Blob Storage | Cloud output storage |
| Azure DefaultAzureCredential | Secure authentication |
| Prefect | Pipeline orchestration |
| python-dotenv | Environment variable management |

---

## How to Run

```bash
# 1. Clone the repository
git clone https://github.com/VasiliSolap/weather-etl-pipeline.git
cd weather-etl-pipeline

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set up environment variables
cp .env.example .env
# Edit .env and add your OPENAI_API_KEY

# 5. Run the pipeline
python pipeline.py
```

By default the pipeline uses **Seattle, WA** coordinates. To use different coordinates:

```python
etl_pipeline(latitude=40.7128, longitude=-74.0060)  # New York
```

---

## Output

Results are saved to Azure Blob Storage at:
```
pipeline-data/final/{YYYY-MM-DD}/weather_etl.json
```

Each record looks like:
```json
{
  "time": "2025-06-01T08:00",
  "temperature_2m": 14.2,
  "precipitation": 0.0,
  "conditions": "good"
}
```
