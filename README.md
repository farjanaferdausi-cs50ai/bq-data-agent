# BQ Data Agent

A reasoning-first AI agent that investigates a BigQuery dataset, verifies its own assumptions against live data, and answers open-ended business questions with evidence-backed, traceable reasoning. Built with Google's Agent Development Kit (ADK), Gemini, and the BigQuery MCP Server, deployed serverlessly on Cloud Run.

**Live demo:** https://bq-data-agent-340378467472.asia-southeast1.run.app

Built for Track 2 ("Turn Business Data into Strategic Decisions") of the Google Cloud Gen AI Academy APAC Edition (Hack2skill × Google Cloud), Cohort 3.

## What it does

I gave the agent a simple business question: *"We have budget for 3 coffee trucks. We want to find the best Citi Bike stations to place our coffee trucks."*

Instead of answering from prior knowledge, the agent:

1. Investigates the `bigquery-public-data.new_york_citibike` dataset from scratch — listing tables, inspecting schemas, and checking real column values.
2. Formulates a plan based on what the data actually contains, not assumptions.
3. Writes SQL, validates it with a **Dry Run**, and only then executes it read-only.
4. Synthesizes the results into a ranked, explainable recommendation.

The output: three specific station recommendations — Pershing Square North (Grand Central), 8th Avenue & W 31st Street (Penn Station), and Union Square North — each backed by a query I can inspect, not a guess.

Open the live demo, start a new session, and try it with the same question or one of your own.

## Why an agent, not a script

A single SQL query answers one question. An agent that can explore the schema, question its own assumptions, and re-plan based on what it finds can answer questions I haven't thought to ask yet. The interesting engineering problem here wasn't writing SQL — it was designing the constraints that let an LLM operate safely and verifiably against a real data warehouse.

## Key design decisions

- **Read-only by design** — `tool_filter` only exposes `get_dataset_info`, `list_table_ids`, `get_table_info`, and `execute_sql_readonly`. There's no write path, by construction.
- **No hardcoded credentials** — the agent authenticates to the BigQuery MCP Server via Application Default Credentials (ADC), so it runs as whatever identity its environment provides: my own account locally, the Cloud Run service account in production.
- **Mandatory Dry Run** — every generated query is validated for syntax and cost before it executes.
- **Explicit anti-hallucination instruction** — the system prompt requires the agent to verify schema, types, and value sets against the live dataset instead of assuming what a "typical" dataset looks like.

## Architecture

```
User question
     │
     ▼
ADK LlmAgent (Gemini) — reasons, plans, calls tools
     │
     ▼
BigQuery MCP Server ──► bigquery-public-data.new_york_citibike
     │   get_dataset_info / list_table_ids / get_table_info / execute_sql_readonly
     ▼
Ranked, evidence-backed answer
```

Runs on **Cloud Run**, connects to BigQuery through the fully managed **BigQuery MCP Server** (Model Context Protocol) instead of a hand-rolled REST layer, and is orchestrated with ADK's `LlmAgent`.

## Tech stack

- [Agent Development Kit (ADK)](https://google.github.io/adk-docs/) — agent orchestration
- Gemini (`gemini-3.6-flash`) via Agent Platform
- BigQuery MCP Server — Model Context Protocol connection to BigQuery
- Google Cloud Run — serverless deployment
- Python 3

## Project structure

```
bq-data-agent/
├── data_agent/
│   ├── __init__.py
│   ├── agent.py          # agent definition, tools, system instruction
│   └── requirements.txt  # google-adk, mcp
├── .gitignore
└── README.md
```

## Prerequisites

- A Google Cloud project with billing enabled
- [`gcloud` CLI](https://cloud.google.com/sdk/docs/install), authenticated
- [`uv`](https://docs.astral.sh/uv/) installed (used to run the `adk` CLI directly, no separate install step)

## Setup

```bash
gcloud config set project YOUR_PROJECT_ID
gcloud config set run/region asia-southeast1   # or any Cloud Run–supported region

export GOOGLE_CLOUD_PROJECT="${GOOGLE_CLOUD_PROJECT:-$(gcloud config get-value project -q)}"
export GOOGLE_CLOUD_REGION="${GOOGLE_CLOUD_REGION:-$(gcloud config get-value run/region -q)}"
export GOOGLE_GENAI_USE_ENTERPRISE="True"
export GOOGLE_CLOUD_LOCATION="global"

gcloud services enable --project "${GOOGLE_CLOUD_PROJECT}" \
    run.googleapis.com \
    cloudbuild.googleapis.com \
    artifactregistry.googleapis.com \
    bigquery.googleapis.com \
    aiplatform.googleapis.com
```

I keep these exports in a local `env.sh` and run `source env.sh` — that file is intentionally excluded via `.gitignore` since it holds project-specific values.

## Run locally

```bash
uv tool run --with "mcp==1.29.0" --from "google-adk[mcp]==2.4.0" adk web --allow_origins="*" --port 8080 .
```

Open `http://localhost:8080`, select `data_agent`, and ask it something — for example:

> What data do you have?

## Deploy to Cloud Run

```bash
uv tool run --from google-adk==2.4.0 \
  adk deploy cloud_run \
      --with_ui \
      --project $GOOGLE_CLOUD_PROJECT \
      --region $GOOGLE_CLOUD_REGION \
      --service_name bq-data-agent \
      --app_name data_agent \
      data_agent \
      -- \
      --allow-unauthenticated \
      --max-instances 1 \
      --labels dev-tutorial=codelab-cloud-run-adk-gemini-bq-mcp \
      --set-env-vars GOOGLE_GENAI_USE_ENTERPRISE=True,GOOGLE_CLOUD_PROJECT=${GOOGLE_CLOUD_PROJECT},GOOGLE_CLOUD_LOCATION=${GOOGLE_CLOUD_LOCATION}
```

The Cloud Run service account needs **BigQuery Data Viewer** on the dataset and **BigQuery Job User** on the project — nothing else, since the agent authenticates via ADC rather than a service account key.

Retrieve the deployed URL any time with:

```bash
gcloud run services describe bq-data-agent \
  --project $GOOGLE_CLOUD_PROJECT \
  --region $GOOGLE_CLOUD_REGION \
  --format 'value(status.url)'
```

## Dataset

[`bigquery-public-data.new_york_citibike`](https://cloud.google.com/bigquery/public-data) — NYC Citi Bike trip and station data, used here as a proxy for commuter foot-traffic patterns.

## Write-up

I wrote a longer engineering breakdown of the design decisions and results on Medium: [medium.com/@farjana.rafi1983](https://medium.com/@farjana.rafi1983)

## Related project

Track 1 of the same program — an AI Barista Agent using RAG grounding, also built with ADK and deployed on Cloud Run: [AI-Barista-Agent-RAG-CloudRun](https://github.com/farjanaferdausi-cs50ai/AI-Barista-Agent-RAG-CloudRun)

## Author

**Farjana Ferdausi**
[github.com/farjanaferdausi-cs50ai](https://github.com/farjanaferdausi-cs50ai)

---
*Built by following Google Cloud's official codelab "Build and Deploy AI Agents with Gemini and BigQuery MCP Server in Cloud Run," then extended with an original business scenario, local testing, live Cloud Run deployment, and a full write-up.*
