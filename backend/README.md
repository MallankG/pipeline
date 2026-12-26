# Unified ETL Backend

FastAPI service for the Unified ETL platform. See the [main README](../README.md) for full setup.

## Structure

- `api/main.py`: app setup, CORS, routers and the `/health` check
- `api/routes/datasets.py`: datasets, versions, sources, assets, labels and jobs
- `api/routes/jobs.py`: read or run a pipeline job
- `api/routes/chat.py`: plain-English questions turned into read-only SQL with Gemini
- `api/tasks.py`: the ETL pipeline (ingest, process, EDA, export)
- `api/websocket.py`: live job logs at `/ws/jobs/{job_id}`
- `api/auth.py`, `api/db.py`: Supabase auth check and clients

Pipeline jobs run with FastAPI `BackgroundTasks`, so there is no separate worker or queue.

## Run

```bash
cd backend/api
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Put `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_STORAGE_BUCKET_PROCESSED` and `CORS_ORIGINS` in `backend/api/.env`. `GEMINI_API_KEY` is needed only for the query page.

## Deploy

The root `render.yaml` builds `api/Dockerfile` on Render.
