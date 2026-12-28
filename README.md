# Unified ETL Platform

A web app to collect raw data from many sources, clean and label it, and export versioned datasets ready for AI training.

ETL means Extract, Transform, Load: pull data in, clean and reshape it, then save it somewhere useful.

**[Live site](https://data-etl-pipeline.vercel.app)** (the tools need a free account)

![Unified ETL landing page with an example dataset card and the connect, curate and export steps](docs/images/landing.jpg)

## What it does

- **Sign in** with email and password (Supabase Auth).
- **Datasets and versions:** create a dataset of type `image`, `text` or `numerical`, then keep many versions of it. Dataset names are unique per user.
- **Sources:** upload files, or register source URIs for storage buckets (S3, GCS, Azure Blob), warehouses (Snowflake, BigQuery, Databricks), databases (Postgres, MongoDB) and streams (Kafka, Kinesis). You can add more data to an existing version.
- **Curation pipeline:** one job runs ingest, process, EDA and export, and updates the version status at each step (ingesting, processing, EDA, exporting, processed or failed). File types are detected and fixed during upload.
- **EDA** (Exploratory Data Analysis, a first look at the data): counts by media type and status, shown as a summary table.
- **Labeling:** add labels by hand, or run a simple baseline auto-label.
- **Export:** a final manifest with all assets, labels and lineage (where each item came from) is saved to Supabase Storage.
- **Live job logs** over a WebSocket while a pipeline runs.
- **Ask in plain English:** the query page turns a question into a read-only SQL query with Gemini, runs it on your dataset and explains the result.
- A team page exists in the UI, but team roles are not wired to the backend yet.

## Tech stack

- **Frontend:** Next.js 14, React 18, TypeScript, Recharts (`frontend/`)
- **Backend:** FastAPI, pandas, Pillow (`backend/api/`). Pipeline jobs run with FastAPI `BackgroundTasks`, so no separate worker is needed.
- **Data, auth and storage:** Supabase (Postgres with Row Level Security, Auth, Storage)
- **AI query:** Google Gemini (`google-generativeai`)
- **Deploy:** Vercel (frontend), Render with Docker (backend)

## Project structure

```text
frontend/             Next.js app (deploy to Vercel)
  app/(public)/       Landing and auth pages
  app/(app)/          Dashboard, datasets, connectors, labeling, query, team
  components/         API client, Supabase session, job WebSocket hook, shared UI
backend/api/          FastAPI app
  main.py             App setup, CORS, routers, /health
  routes/             datasets, jobs, chat (AI query)
  tasks.py            The ETL pipeline
  websocket.py        Live job logs
  Dockerfile
infra/supabase/
  schema.sql          Tables and RLS policies
docs/PRD.md           Product requirements
archive/              Small sample data (Iris CSV and SQLite)
render.yaml           Render blueprint for the backend
docker-compose.yml    Optional local Postgres
```

## Setup

You need Node.js 20+, Python 3.11+ and a Supabase project.

### 1) Supabase

1. Create a Supabase project.
2. Run `infra/supabase/schema.sql` in the SQL editor.
3. Create two storage buckets: `raw` and `processed`.
4. Turn on the email/password provider in Supabase Auth.

### 2) Environment variables

`.env.example` lists them all. Copy the frontend part to `frontend/.env.local` and the backend part to `backend/api/.env`.

Frontend:

```bash
NEXT_PUBLIC_API_BASE=http://localhost:8000
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

Backend:

```bash
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
SUPABASE_STORAGE_BUCKET_RAW=raw
SUPABASE_STORAGE_BUCKET_PROCESSED=processed
CORS_ORIGINS=http://localhost:3000
# Optional, for the plain-English query page
GEMINI_API_KEY=
# Optional, direct Postgres URL for the query page (otherwise built from the Supabase values)
DATABASE_URL=
```

### 3) Run the API

```bash
cd backend/api
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

### 4) Run the web app

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:3000.

## Build checks

```bash
cd frontend && npm run build
python3 -m compileall backend/api
```

## Deployment

- **Vercel (frontend):** root directory `frontend`. Set `NEXT_PUBLIC_API_BASE`, `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`.
- **Render (backend):** use the root `render.yaml` blueprint. It builds `backend/api/Dockerfile` from the repo root. Set the Supabase variables in the Render dashboard.

## Security model

- Every API route needs a bearer token, except `/health`.
- The API checks the user with Supabase Auth and uses a client scoped to that user, so Row Level Security (database rules that only return your own rows) applies.
- Datasets, versions, sources, assets and jobs belong to one owner.
- AI-generated SQL must be a `SELECT`, must mention the dataset, and runs in a read-only session.

## Why

Getting data ready for ML is often the slowest part of a project. Files sit in different places, formats are mixed, and it is hard to know which version of the data trained which model. I wanted one workflow that pulls data in, cleans and labels it, keeps every version, and exports a dataset with a record of where each item came from.

## What I learned

- Running a multi-step ETL job with FastAPI `BackgroundTasks` and streaming its logs to the browser over a WebSocket.
- Using Supabase Row Level Security, with a per-user client, so the database itself keeps each user's data private.
- Designing versioned datasets and an export manifest that keeps lineage.
- Letting an LLM write SQL safely: allow only `SELECT`, check the dataset scope, and run in a read-only session.
- Deploying a split app: Next.js on Vercel and a Dockerized FastAPI service on Render.

## License

MIT License with Claude Restriction. See [LICENSE](LICENSE).
