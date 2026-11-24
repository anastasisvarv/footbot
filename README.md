# Footbot — AI Football Match Predictor

**Bachelor's Thesis Project — Grade: 10/10 (Excellent)**

Footbot is an end-to-end football prediction web application that combines a conversational AI interface, automated football-data processing, statistical match prediction, and a browser-based frontend.

The project was designed as a modular software system rather than a single script, with separate layers for data ingestion, domain logic, prediction, conversational actions, and presentation.

## What it does

- Predicts football match outcomes with a Poisson-based statistical model
- Supports natural-language queries through a Rasa chatbot
- Provides team statistics, standings, recent form, comparisons, and head-to-head queries
- Scrapes and processes football data automatically
- Stores prepared datasets locally in Parquet and JSON
- Exposes the chatbot through a REST-style integration to the frontend
- Includes automated unit tests for the prediction and data-repository logic

## Tech stack

**Backend & AI**
- Python 3.10
- Rasa 3.6
- TensorFlow
- pandas
- NumPy / SciPy

**Data**
- Web scraping
- Parquet
- JSON
- PyArrow

**Frontend**
- HTML
- CSS
- JavaScript
- Chart.js

**Testing & Tools**
- pytest
- Git / GitHub

## Architecture

```text
Browser Frontend
      |
      | POST /webhooks/rest/webhook
      v
Rasa Server :5005
      |
      v
Custom Action Server :5055
      |
      +--> Prediction Engine
      +--> Data Repository
      +--> Team / League Resolution
      |
      v
Parquet + JSON Data Layer
      ^
      |
Automated Data Pipeline
(scraping -> cleaning -> validation -> storage)
```

The application separates responsibilities across the frontend, Rasa conversational layer, custom backend actions, prediction engine, data repository, and data pipeline.

## Prediction engine

The prediction system uses a Poisson-based football model with:

- home/away venue-aware statistics
- exponentially weighted recent matches
- league-level scoring averages
- probabilistic 1X2 outputs

Model evaluation includes:

- Accuracy
- Brier Score
- Ranked Probability Score (RPS)

Example evaluation from the project:

| Metric | Poisson model |
|---|---:|
| Accuracy | 0.4777 |
| Brier Score | 0.5891 |
| RPS | 0.2021 |

The evaluation script also compares the model against home-bias, uniform, and historical-frequency baselines.

## Conversational interface

Footbot supports 9 intents, including:

- match prediction
- team statistics
- team comparison
- league standings
- recent form
- head-to-head history

Rasa handles intent classification, entity extraction, dialogue management, and custom action routing.

## Supported leagues

- Premier League
- La Liga
- Serie A
- Bundesliga
- Ligue 1
- Super League Greece

The data pipeline stores the current season plus two previous seasons for each supported league.

## Automated tests

The project includes **52 unit tests**:

- 28 tests for the prediction engine
- 24 tests for the data repository

```bash
pytest tests/ -v
```

Tests cover prediction probabilities, edge cases, venue splits, league averages, team and league resolution, statistics, and repository behaviour.

## Project structure

```text
footbot/
├── pipeline/                 # scraping, transformation, validation, storage
├── rasa/
│   ├── actions/              # custom backend actions and prediction logic
│   ├── data/                 # NLU training data, rules and stories
│   ├── config.yml
│   └── domain.yml
├── tests/                    # automated unit tests
├── evaluate.py               # model evaluation / backtesting
├── server.py                 # frontend server + Rasa proxy
├── index.html
├── script.js
└── styles.css
```

## Running locally

### Requirements

- Python 3.10.14
- Google Chrome for the scraper

### Setup

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Refresh data

```bash
python -m pipeline update
python -m pipeline validate
```

### Train Rasa

```bash
rasa train \
  --domain rasa/domain.yml \
  --data rasa/data \
  --config rasa/config.yml \
  --out rasa/models/
```

### Start the application

```bash
./start.sh
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

## Why I built it

Footbot was developed as my Bachelor's thesis in Computer Science. The goal was to build a complete software project that combines backend development, data engineering, statistical modelling, conversational AI, frontend integration, and automated testing in one maintainable architecture.

**Thesis grade: 10/10 (Excellent).**
